---
title: "Understand license notices"
description: "What the VSM license notices mean, who sees them, and how VSM counts physical nodes against the license."
semantic_keywords:
  - "VSM license notices meaning"
  - "VSM physical node license count"
  - "VSM license grace period mutations paused"
use_cases:
  - understand_license_notices
  - count_licensed_physical_nodes
  - respond_to_license_grace_period
tags:
  - vsm
  - license
  - license-notices
  - physical-nodes
  - compliance
categories:
  - VSM
  - Platform Overview
---

# Understand license notices

VSM shows a notice when its own license needs attention. This is the license for VSM itself, separate from each VergeOS System's license.

**Applies to:** Both

Compliant VSM licenses show no notice in the shared page shell or Overview. Platform administrators can review the free tier or paid license, status, and usage in **Settings > License**. This is the license for VSM itself. VergeOS license information shown for an individual System describes that System's separate entitlement.

The free tier needs no activation or registration and covers two physical nodes in total across managed Systems. Paid licenses set a higher aggregate physical-node cap. Virtual nodes do not consume that cap. A System going offline or being disabled does not remove its last verified physical nodes from usage. Platform administrators see the fleet count in Settings. Other users see grace, degraded, or unavailable-status warnings without gaining access to fleet-wide licensing details; their recovery guidance is to contact a platform administrator.

When a license requires attention, platform administrators also see **Review VSM product license** in the fleet-wide **Alerts** list, with a link to Settings. A compliant license permits normal operations within your permissions; adding a System still requires enough verified node capacity.

| Notice | What it means for your work |
| --- | --- |
| **License grace period — onboarding paused** | The annual run term expired or synchronized physical usage exceeded the cap. New-System admission stops immediately. Existing managed operations continue until the displayed grace deadline; the usual grace period is 30 days, as specified by the license. |
| **License requires attention — mutations paused** | Grace has ended. New managed-System changes are rejected. A request queued earlier can also fail its license check before dispatch; already-dispatched work continues. |
| **License status is unavailable** | VSM could not read licensing status. Refresh and contact a platform administrator if it persists. This notice does not by itself establish that the license expired. |

In grace or degraded state you can still investigate inventory, health, alarms, metrics, and logs. Background inventory sync continues. Recovery and System removal remain available to authorized administrators. A licensing warning does not stop workloads running on VergeOS.

If a managed action fails with `license_degraded`, retain the action ID and ask a platform administrator to review the license. After recovery, prepare a new action and confirm it as usual; failed requests do not automatically restart. The contextual assistant follows the same checks as native actions.

A perpetual license does not expire its right to run VSM. Its **Updates and support through** date separately controls eligibility for newer VSM releases; lapsed maintenance alone does not pause managed operations.

Platform administrators can select **Manage license** or open **Settings > License** to install a renewal, check usage, or manage reporting. See [Manage the VSM license](../system-administration/license.md).

## Physical-node counts

The System list and detail distinguish physical licensing quantity from inventory node totals. **Not confirmed** or **unconfirmed** means the quantity is incomplete: review the known physical, excluded nonphysical, and unknown counts and the reported reason. Failed enumeration, stale evidence, pending reconciliation, or unknown identity prevents an authoritative quantity, including zero.

A parent System's hosted tenant nodes do not add physical licenses. Platform administrators see fleet usage in **Settings > License**; it keeps the last-known usage of offline and disabled Systems. Tenant endpoints cannot be onboarded; add their parent System instead.
