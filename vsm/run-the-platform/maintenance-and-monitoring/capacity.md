---
title: "Review capacity and optimization"
description: "See which resource runs out first on each System, and where you can reclaim or rightsize resources."
semantic_keywords:
  - "VSM capacity runway resource"
  - "VSM reclaim rightsize resources"
  - "VSM capacity optimization recommendations"
use_cases:
  - assess_capacity_runway
  - reclaim_unused_resources
  - rightsize_virtual_machines
  - review_recommendation_quality
tags:
  - vsm
  - capacity
  - optimization
  - rightsizing
  - reclaim
  - forecast
categories:
  - VSM
  - Maintenance and Monitoring
---

# Review capacity and optimization

Open **Manage > Capacity** to see which resource runs out first on each System, and where you can reclaim or rightsize resources. Recommendations are evidence for your decisions; VSM does not change your Systems unless you launch and confirm an action.

**Applies to:** Both

**Required role:** Any role with the System in scope can view. Exclusions require **System administrator** on that System or **Platform administrator**. **Power off…** requires a role that can run VM actions.

The page has four tabs: **Assess**, **Reclaim**, **Rightsize**, and **Quality**.

## Assess

**Assess** ranks Systems by the resource that runs out first and estimates the time remaining from recent trends.

- Columns: **System**, **State** (OK, At risk, or Unknown), **Limiting resource** (CPU, memory, or a storage tier), **Time remaining**, **Confidence**, and **Evaluated**.
- Filter by state or limiting resource.
- Open a System to see each resource's current use, trend, time remaining, headroom with one or two nodes lost (**N+1**, **N+2**), confidence, and sample count.

If a System shows "Insufficient history", VSM has not collected enough days of data for an estimate yet. Select **Open data quality** to check its sources.

## Reclaim

**Reclaim** lists resources that may be recoverable: VMs that are **Powered off** or **Idle**, and **Aged snapshots**.

- Columns: **System**, **Object**, **Kind**, **Evidence**, **Reclaimable**, **Confidence**, and **Evaluated**. Filter by kind.
- The summary totals reclaimable cores, memory, VM slots, and storage. Objects without enough evidence are listed separately and not counted.
- **Exclude** removes an object from analysis, for example a VM kept off on purpose. Enter a reason; the exclusion is audited.
- **Power off…** (idle VMs only) launches a **Power off idle VM** action with a preview and typed confirmation. Confirm the VM's owner agrees before you power it off.

VSM 1.1.1 has no control to remove an exclusion. Add exclusions deliberately. If you need one removed, contact VergeIO support.

## Rightsize

**Rightsize** recommends CPU and memory changes for each VM, based on its projected peak use. It is informational only: VSM does not resize VMs. Apply changes on the System yourself.

- Filter by **Direction** (Downsize or Upsize) and **Resource** (CPU or Memory). Review upsize rows first.
- Open a row to see current allocation, observed and projected peak, the recommended allocation, the evidence window, and **How this is derived**.
- Recommendations without enough evidence are listed under "Why unknown".
- Use **Exclude** for VMs you want left out of recommendations.

## Quality

**Recommendation quality** shows how Reclaim and Rightsize recommendations were used: how many were viewed, accepted, excluded, and snoozed in the window you choose. Use it to judge whether recommendations fit your environment. If data is not current, a card shows **Not measured** with the reason. **Invalidated** and **Recurrent** show **Not tracked yet** until that telemetry is connected.

## Before you act on a recommendation

- Check that the System's metrics and inventory are fresh.
- Confirm the workload owner, the observed window, and any operational policy, such as standby VMs.
- Prefer excluding an object over ignoring it, so the reason is recorded.
