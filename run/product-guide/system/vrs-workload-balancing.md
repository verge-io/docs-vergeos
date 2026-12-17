---
title: "VRS Workload Balancing"
description: "Guide to VRS, which keeps compute clusters balanced by recommending or automatically performing live migrations, with affinity and anti-affinity awareness through HA Groups."
semantic_keywords:
  - "VRS automatic VM load balancing across nodes"
  - "rebalance cluster hotspots live migration"
  - "VM affinity anti-affinity HA group tags"
  - "VRS automation level manual partial full"
  - "VRS recommendations apply dismiss decision history"
  - "VRS cannot balance drain stalled alarm"
use_cases:
  - enable_automatic_workload_balancing
  - configure_vrs_automation_level
  - set_per_vm_vrs_policy
  - configure_ha_group_affinity
  - review_vrs_recommendations
  - troubleshoot_vrs_refused_moves
tags:
  - virtual-machines
  - vrs
  - load-balancing
  - live-migration
  - affinity
  - ha-groups
  - cluster
  - scheduling
categories:
  - System Administration
---

# VRS Workload Balancing

VRS keeps a compute cluster balanced. VergeOS has always balanced workloads at power on through initial placement; starting in **VergeOS 27.1**, VRS adds runtime balancing. It continuously watches node utilization and, when a node runs hotter than its target, recommends or automatically performs live migrations to relieve the hotspot.

{% hint style="info" %}
**VRS only ever relocates workloads by live migration.** It never changes a workload's power state or configuration. VRS does not block or alter migrations started by an operator, and it never interferes with migrating workloads off a node that is put into maintenance mode. These migrations proceed even for VMs whose VRS Policy is ***Off***.
{% endhint %}

## Overview

VRS:

* Monitors CPU and memory utilization of each node at a regular interval (every 5 minutes by default)
* Scores every running workload's contribution to its node's pressure
* Identifies hot nodes and selects the best workload to move and the best node to move it to
* Records, recommends, or performs each move, depending on the cluster's [automation level](#automation-levels)
* Respects affinity and anti-affinity rules defined with [HA Groups](#ha-groups-affinity-and-anti-affinity)
* Can rebalance immediately after a cluster topology change, such as when a node starts or is taken out of maintenance mode
* Records every proposal, applied move, and refusal in a decision history, including who acted, when, and why

## Key Concepts

* **Workload:** Any machine VRS can schedule: a VM, a tenant node, a vnet, a service container, or a VMware container.
* **Pressure:** A node's utilization, measured as the highest of host CPU %, VM CPU %, committed memory %, and host physical memory %. The highest component is the node's *binding resource* (CPU or memory).
* **Hot node:** A node whose pressure meets or exceeds the threshold for its binding resource. Thresholds come from the cluster's aggressiveness setting.
* **Decision:** One recorded proposal (or refusal) to move one workload from one node to another.
* **HA Group:** A tag used to keep related workloads apart (anti-affinity) or together (affinity).
* **VRS Policy:** A per-VM setting that controls whether VRS may move the VM at runtime.

## Automation Levels

The **VRS Automation Level** is set per compute cluster and determines what VRS does with the moves it identifies.

| Level | Behavior |
| ----- | -------- |
| ***Manual*** (default) | Placement at power on only (the existing placement behavior, now affinity-aware). VRS does not evaluate or record runtime moves. Existing systems see no change in behavior other than the always-on [VRS Drain Stalled](#vrs-drain-stalled) alarm. |
| ***Partial*** | VRS evaluates the cluster fully but never moves anything on its own. Each proposed move appears as a pending recommendation that an operator can apply or dismiss. |
| ***Full*** | VRS performs recommended moves automatically. Decisions made automatically show **VRS** as the actor; moves an operator applies show the operator's name. |

{% hint style="success" %}
**Recommended rollout:** Start with ***Partial*** to review the moves VRS would make on your cluster. Once you're comfortable with its recommendations, switch to ***Full***.
{% endhint %}

Changing the automation level has the following effects:

* **All pending recommendations expire immediately** when the level actually changes (saving the settings without changing the level expires nothing). The new level starts clean.
* After switching to ***Full***, VRS begins acting once each workload's regular cooldown has passed.
* Switching to ***Manual*** never aborts in-flight migrations; they complete normally. A standing [VRS Cannot Balance](#vrs-cannot-balance) alarm is cleared.

## VRS Settings

VRS settings are configured per compute cluster.

| Setting | Description |
| ------- | ----------- |
| **VRS Automation Level** | ***Manual***, ***Partial***, or ***Full***. See [Automation Levels](#automation-levels). |
| **Evaluation Interval** | How often VRS evaluates the cluster. Default 300 seconds (5 minutes); minimum 60 seconds. |
| **Aggressiveness** | Determines the CPU and RAM thresholds at which a node is considered hot. |
| **Rebalance on Topology Change** | When enabled, VRS evaluates the cluster immediately after a node joins or leaves, or enters or leaves maintenance mode, rather than waiting for the next interval. |
| **Max Moves per Evaluation** | Maximum number of moves VRS creates in a single evaluation across the whole cluster. |
| **Allow HA Failover Reserve** | When enabled, the HA failover reserve is included in a node's committed memory calculation. |
| **Allow Tenant Nodes** | When enabled, tenant nodes can be moved by VRS. |
| **Allow Make-Room Moves** | When enabled, VRS can move another workload to free capacity for a blocked one. See [Make-Room Moves](#make-room-moves). |
| **Cooldown** | Per-workload window after a move or recommendation during which the workload is not considered again. |
| **History Retention** | How long decision history is kept. Default 30 days. |

{% hint style="info" %}
The RAM threshold used to find hot nodes comes from the aggressiveness setting, not the cluster's **Target RAM %**. Target RAM % is the placement target nodes are kept just under, so it is not used as an over-target check.
{% endhint %}

## Per-VM VRS Policy

Each VM has a **VRS Policy** that controls whether VRS can move it:

* ***Cluster Balanced*** (default): VRS may move the VM at runtime.
* ***Startup Only***: The VM is placed at power on but never moved by VRS at runtime.
* ***Off***: VRS never moves the VM. The VM is still migrated off its node when that node is put into maintenance mode, and operators can still migrate it manually.

Clones inherit the source VM's VRS Policy.

{% hint style="success" %}
Use ***Startup Only*** or ***Off*** for workloads that are sensitive to migration, such as latency-sensitive applications or VMs with licensing tied to a specific host.
{% endhint %}

## HA Groups: Affinity and Anti-Affinity

HA Groups let you control which workloads run together and which run apart. An HA Group is a tag in the pinned **HA Group** tag category (see [Tags](tags.md) for working with tags). A workload joins a group through two fields:

* **HA Group:** Select the HA Group tag.
* **Positive Affinity:** Checkbox that sets the group's behavior for this workload.

| Mode | Behavior |
| ---- | -------- |
| **Negative affinity** (default, checkbox cleared) | Members of the same group should run on **different** nodes (anti-affinity). This is a hard rule: VRS refuses any move that would place a workload on a node already hosting a member of its group, and placement at power on will not put the workload on such a node. |
| **Positive affinity** (checkbox selected) | Members of the same group prefer to run on the **same** node (keep together). This is a soft preference: VRS prefers a node that already hosts a group member, but if none qualifies, the workload may still be moved elsewhere rather than left on a hot node. Positive affinity never forces an unsafe or capacity-violating move. |

{% hint style="info" %}
**Positive Affinity** can be selected without a group assigned; it has no effect until a group is assigned. The setting is retained if the group is later cleared or its tag deleted.
{% endhint %}

Additional HA Group behavior:

* An HA Group tag cannot be moved to a different tag category while workloads are assigned to it, and a workload cannot be assigned a tag outside the HA Group category.
* Snapshots, clones, and tenant recovery match HA Groups by **name**. If a matching tag doesn't exist on the destination system, it is created. Positive or negative affinity is carried separately from the name.
* Affinity affects only where a workload is moved to, never which workload VRS chooses to move off a hot node.

### Legacy HA Group Field Compatibility

Earlier versions used a free-text HA Group field, where a leading `+` indicated affinity. The legacy field remains supported for older API clients, exports, and snapshots, and values are converted to HA Group tags automatically:

* Writing `+Name` sets the group to **Name** and selects **Positive Affinity**.
* Writing `Name` sets the group to **Name** with negative affinity.
* Writing an empty value clears the group.
* Writing a bare `+` is refused, as it is not a valid group name.

Once a value has been converted, reading the legacy field returns empty; the HA Group tag is authoritative.

## Placement at Power On

Initial placement continues to use best fit by available RAM, now with affinity awareness:

1. VergeOS builds a list of candidate nodes: running nodes, excluding nodes that host members of the workload's negative-affinity groups and nodes excluded for version or device reasons.
2. A preferred node is chosen, in order of precedence: an explicit request, the workload's **Preferred Node** field, a migration's return-home marker, or (for positive affinity) the node hosting a member of its group.
3. VergeOS tries the preferred node first (allowing overcommit), then all nodes (allowing overcommit), and finally, for migrations only, the HA failover reserve. The node with the most available RAM wins.

{% hint style="info" %}
**Preferred Node** is a soft preference. Placement favors it but uses another node when the workload doesn't fit, and VRS may move the workload off it under pressure. The field keeps its original value after such a move.
{% endhint %}

## How VRS Evaluates a Cluster

### When Evaluations Run

* Each cluster is evaluated at most once per **Evaluation Interval**.
* If **Rebalance on Topology Change** is enabled, a change to the cluster's nodes (a node joining or leaving, or entering or leaving maintenance mode) triggers an evaluation right away.
* The first evaluation after a controller restart only collects scores and proposes nothing, so a restart can never cause a burst of moves based on outdated state.

### What an Evaluation Does

1. **Score nodes.** VRS calculates each node's pressure from host CPU, VM CPU, committed memory, and host physical memory.
   * *Committed memory* is the total RAM of running workloads compared against available VM RAM plus overcommit. It answers "can another workload fit here?"
   * *Host physical memory* is the node's actual RAM usage, including hypervisor overhead. It answers "is the host itself running out?" and can show a node as hot even when committed memory has room.

   Both memory signals are compared against the same RAM threshold, and the worse of the two counts.
2. **Find hot nodes.** A node is hot when its pressure meets or exceeds the threshold for its binding resource.
3. **Score workloads.** Each workload is scored by its share of its node's binding resource. Scores and eligibility are shown in the **Balancing** table.
4. **Screen candidates.** Workloads that can't be moved are listed with the reason (see [Workload Eligibility](#workload-eligibility)).
5. **Pick moves.** Hot nodes are processed from highest to lowest pressure. For each, VRS tries up to three of the highest-contributing eligible workloads, within the cluster-wide **Max Moves per Evaluation** limit.
6. **Choose a target.** The workload goes to the node with the lowest projected pressure after the move, provided that node is running, is not the source, has no affinity conflict, has not refused this workload recently, and would stay below both thresholds. For positive affinity, nodes hosting group members are tried first.
7. **Record or refuse.** A successful selection creates a decision (a pending recommendation in ***Partial***; dispatched immediately in ***Full***). Every refusal is also recorded, with a reason visible in the UI.

Moves within one evaluation account for each other: once a move is chosen, the next one is projected against the post-move state, so a target with room for only one workload never receives two. Once a hot node has been brought below its threshold, no further moves are spent on it.

### Workload Eligibility

A workload is a candidate for a move only when all of the following are true:

* It is running, its node agent is running, and it is not already migrating.
* It is migratable and doesn't carry a return-home pin.
* It started at least **15 minutes** ago. (A freshly started workload's resource usage isn't representative yet.)
* Its **VRS Policy** is not ***Off*** or ***Startup Only***.
* Current usage statistics exist and are fresh (no older than twice the evaluation interval).
* Live migration is technically possible: no attached GPU or vGPU (unless vGPU live migration is allowed), no host-pinned CPU type with nested virtualization, and nested virtualization migration allowed by the cluster if applicable. See [Live Migrations](../virtual-machines/live-migrations.md) for cluster requirements.
* For tenant nodes: **Allow Tenant Nodes** is enabled.

## Working with Recommendations

In ***Partial*** mode, each proposed move appears as a pending recommendation.

* **Apply** runs the move through the same path as ***Full*** mode. Before migrating, VRS re-verifies the automation level, VRS Policy, current target capacity, affinity, and migratability. Applying is safe to click more than once; only one migration is started.
* **Dismiss** prevents the same recommendation for that workload until its cooldown passes. After that, the workload is a normal candidate again and the move may be proposed again. To keep a workload from being recommended for longer, raise the cooldown or set its **VRS Policy** to ***Off***.

{% hint style="info" %}
A short cooldown means dismissed recommendations can reappear quickly. Dismissal is a one-time decision, not a standing veto.
{% endhint %}

### Decision States

| State | Meaning |
| ----- | ------- |
| ***pending*** | Recommendation waiting for an operator to apply or dismiss (***Partial***) |
| ***dispatched*** | Migration has been started |
| ***applied*** | Workload was observed running on the target (or on another node) |
| ***failed*** | Workload was not running, no longer exists, or the dispatch timeout passed |
| ***declined*** | Move was rejected during re-verification |
| ***expired*** | Recommendation went stale or the automation level changed |
| ***dismissed*** | An operator dismissed the recommendation |
| ***suppressed*** | VRS considered a move and refused it (see [Refusal Reasons](#refusal-reasons)) |

The dispatch timeout is 15 minutes. A migration that is still actively transferring is given up to four extensions rather than being marked failed mid-transfer.

### Refusal Reasons

When VRS considers a move and refuses it, the reason is recorded. At most six distinct refusals are recorded per cluster per evaluation.

| Reason | Meaning |
| ------ | ------- |
| **a recommendation is already pending** | The workload already has an outstanding recommendation. |
| **cool-down** | The workload was moved or recommended within its cooldown window. |
| **not enough pressure relief** | The move would not reduce the source node's pressure by the minimum amount. |
| **anti-oscillation** | The move would reverse a recent move of this workload. |
| **no eligible target node** | No node can take the workload without going hot or breaking affinity. |
| **no target with free capacity** | No node has capacity for the workload. If **Allow Make-Room Moves** is enabled, a chained move is queued instead. |
| **no eligible machine on node …** | Every workload on the hot node is excluded. Check the **Balancing** table for each workload's reason. |
| **cluster blocked: …** | A node is in maintenance, leaving maintenance, or migrating. No proposals are made until it clears. |
| **concurrency limit reached** | The cluster or system-wide limit on in-flight migrations has been reached. |

## Make-Room Moves

Make-room moves are optional and controlled by **Allow Make-Room Moves**. When a hot node's best candidate has nowhere to go, VRS can relocate a different workload (chosen with the same scoring, affinity, and capacity checks) to free capacity for the blocked one.

The chained move is recorded as its own decision with the actor **VRS (make room)**, so both halves of the chain are visible. Make-room moves are made only during balancing evaluations, not when a workload fails to power on.

## VRS Alarms

See [Alarms](../operations/alarms.md) for general information on viewing and managing alarms.

### VRS Cannot Balance

Raised when a cluster has remained over target for several consecutive evaluations (3 by default) and VRS has no remaining options. To avoid false alarms, the count only advances when:

* VRS is allowed to act on the cluster
* No move is dispatched or in flight, and no recommendation is pending (in ***Partial***, an unapplied recommendation is not considered "cannot balance")
* The hot nodes' workloads are not all still within the 15-minute warm-up window
* At least two nodes are running

The alarm message names the blocking condition (such as maintenance or a migration in progress) when there is one. It clears automatically when pressure drops, the automation level changes to ***Manual***, or a move is observed.

### VRS Drain Stalled

Always on, at every automation level including ***Manual***. Raised when a node has been in maintenance mode for 30 minutes with workloads still running on it. It clears automatically when the node leaves maintenance or has no more workloads. VRS never intervenes when workloads are being migrated off a node in maintenance mode. See [Maintenance Mode](../operations/maintenance-mode.md).

## Troubleshooting

**VRS isn't proposing any moves**

* Confirm the automation level is ***Partial*** or ***Full***.
* Check whether any node is actually hot; nodes below the aggressiveness thresholds don't trigger moves.
* Review the **Balancing** table for each workload's eligibility reason (for example, VRS Policy, warm-up, stale statistics, or a non-migratable device).
* If a node is in or leaving maintenance mode, or a migration is in progress, proposals pause until it clears.
* After a controller restart, the first evaluation collects data only.

**A workload keeps getting recommended after I dismiss it**

* Dismissal lasts only through the workload's cooldown. Raise the cooldown, or set the VM's **VRS Policy** to ***Off***.

**Workloads in a positive-affinity group ended up on different nodes**

* Positive affinity is a preference. If no node hosting a group member can take the workload, VRS may still move it elsewhere to relieve a hot node.

**VRS Cannot Balance alarm is raised**

* Check the alarm message for a blocking condition.
* Review refusal reasons in the decision history. Common causes are insufficient capacity across the cluster, strict anti-affinity groups, or many workloads with VRS Policy ***Off***.
* Consider enabling **Allow Make-Room Moves** or adding capacity.

## Best Practices

* Begin with ***Partial*** to review VRS behavior before enabling ***Full***.
* Use negative-affinity HA Groups for redundant application instances (for example, clustered database nodes or domain controllers) so they don't share a node.
* Use positive affinity for workloads that communicate heavily, keeping in mind it is not guaranteed.
* Set **VRS Policy** to ***Startup Only*** or ***Off*** for migration-sensitive workloads.
* Keep enough spare capacity across nodes for VRS to have somewhere to move workloads.
