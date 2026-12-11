---
title: "Platform overview"
description: "How operators use VSM to understand and act on many VergeOS installations: the interface, its concepts, and an investigation workflow."
semantic_keywords:
  - "VSM platform overview concepts"
  - "VSM sign in and navigate"
  - "VSM fleet scope saved views"
  - "VSM quick jump search"
use_cases:
  - understand_vsm_concepts
  - sign_in_to_vsm
  - navigate_vsm_interface
  - set_fleet_scope
  - use_saved_views
tags:
  - vsm
  - platform-overview
  - navigation
  - fleet-scope
  - saved-views
  - sign-in
  - concepts
categories:
  - VSM
  - Platform Overview
---

# Platform overview

VergeOS Multi System Manager (VSM) gives operators one place to understand and act on many VergeOS installations. These pages explain the interface, the concepts behind it, and a practical investigation workflow.

Your role controls which Systems, resources, evidence, and actions you can see. If a page or control described here is missing, it is probably outside your assigned scope, not a product error.

## Concepts

| Term            | Meaning in VSM                                                                     |
| --------------- | ---------------------------------------------------------------------------------- |
| System          | One VergeOS installation: one vSAN and one API endpoint                            |
| Cluster         | A group of VergeOS nodes that supplies compute and storage resources               |
| Node            | A physical server in a VergeOS cluster                                             |
| Tenant          | An isolated administrative and resource boundary inside a System                   |
| Virtual machine | A guest workload managed by VergeOS                                                |
| Alert         | A normalized, prioritized condition that may need attention                        |
| Alarm           | An active or historical event reported by VergeOS                                  |
| Task            | Work reported by a VergeOS System, synchronized into VSM                           |
| Action          | A VSM request and workflow, including preview, confirmation, progress, and outcome |
| Posture         | An operational interpretation organized as Service, Readiness, or Optimization     |
| Freshness       | How recently VSM received the evidence it is showing                               |
| Coverage        | Whether the required source is monitored and inside your current scope             |

VSM reads from its local inventory and telemetry stores. A page can load while one source is stale or unavailable, so freshness and coverage are part of the answer, not decoration.

## Sign in

Open the HTTPS address supplied by your administrator. Select **Sign in with SSO** to use your organization's sign-in.

The only local account is the protected `vsmadmin` account, kept for setup and recovery. Everyone else signs in through the organization's identity provider.

If sign-in succeeds but no Systems are visible, ask an administrator to verify your exact user or group subject, role binding, and assigned scope. Do not ask for platform-administrator access merely to solve an ordinary scope issue.

Open the account menu at the bottom of the left navigation to see the signed-in identity or select **Sign out**. Always sign out on a shared workstation.

## Navigate VSM

The top of the application separates work by outcome:

- **Operate:** Overview, Alerts, Inventory, Metrics, Logs, Tasks, and Actions.
- **Manage:** Systems, Capacity, and Lifecycle.
- **Protect:** Protection, Governance, and Audit.

The left navigation changes with the selected area. Open **Settings** from your account menu at the bottom left.

## Quick jump

Select **Search** or press `Command-K` on macOS or `Ctrl+K` elsewhere. Type a page or System name, use the arrow keys to select a result, and press Enter. Quick jump searches navigation destinations and the Systems already loaded into its bounded list; use the Systems page for a complete large-fleet search.

## Fleet scope

The scope bar below the top navigation controls the fleet and time boundary used across supported pages. Select **Scope** to filter by:

- individual Systems;
- System groups (**Groups**);
- region;
- environment;
- criticality;
- owner;
- relative or custom time range.

The coverage chip reports how many permitted Systems match. Scope follows you between pages and is encoded in the URL. A copied link can reproduce the same view for another user who has permission to see it.

Select **Reset** to return to all permitted Systems. Before drawing a fleet-wide conclusion, check that the scope says what you intend and that the matched count is not partial.

## Saved views

On supported operational pages, select **Save view**, give the current route and filters a name, and optionally share it. Open **Views** to return to a saved view. Each of your views needs a different name; names that differ only in letter case or surrounding spaces count as the same name.

To delete a view, open **Views**, select **Manage views…**, and select the delete button next to it. You can delete only views you saved; views another user shared with you are listed but cannot be deleted.

Shared views are designed not to identify a private System or group scope. Review the resulting view and permissions before using its link in a ticket or runbook.

See [Work with tables](tables.md) for sorting, filtering, and column controls.
