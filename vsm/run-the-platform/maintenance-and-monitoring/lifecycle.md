---
title: "Review lifecycle and updates"
description: "Review each System's version, available updates, pending reboots, certificates, licenses, and update readiness."
semantic_keywords:
  - "VSM VergeOS update readiness"
  - "VSM apply VergeOS updates"
  - "VSM certificate expiry pending reboot"
  - "VSM lifecycle versions licenses"
use_cases:
  - review_system_versions
  - check_update_readiness
  - apply_vergeos_updates
  - track_certificate_expiry
  - recover_failed_update
tags:
  - vsm
  - lifecycle
  - updates
  - certificates
  - reboots
  - licenses
  - readiness
categories:
  - VSM
  - Maintenance and Monitoring
---

# Review lifecycle and updates

Open **Manage > Lifecycle** to see each System's version, available updates, pending reboots, certificates, licenses, and update readiness. VSM computes this from synchronized evidence; opening the page does not contact your Systems.

**Applies to:** Both

**Required role:** Any role with the System in scope can view. **Check for updates** and **Apply updates…** require **System administrator** on the System or **Platform administrator**; for other roles these controls are hidden.

## Read the page

Summary tiles across the top count certificates expiring within 30 and 90 days, unreachable update servers, pending reboots, and available updates. Other tiles count mixed node versions, Systems whose readiness needs attention, and Systems that cannot be assessed.

The table shows each System's **Version / branch**, **Update server**, **Updates**, **Nodes**, **Certificate**, **License**, **Readiness**, **Update readiness**, and **Coverage**. Filter by update state, readiness, reboot, update server, certificate expiry, or coverage.

Unknown or unsupported version evidence is never treated as ready.

## Check update readiness

Select a System's update readiness to open the **Update readiness** drawer. It shows six checks:

- **Update server reachable**
- **Update check recency**
- **Capacity headroom**
- **Redundancy state**
- **Pending reboot debt**
- **Certificate validity**

Each check shows its status, the observed and expected values, the source, and how fresh the evidence is. If checks have not been computed yet, readiness is unknown, never assumed to pass.

If the last update check is stale, select **Check for updates** in the drawer. This asks the System to refresh its available updates. It runs as an action with typed confirmation.

## Apply updates

Before you update a System, check that the target VergeOS release is listed in [Supported VergeOS versions](../../plan-and-deploy/implementation-guide/supported-versions.md).

### Before you begin

- Review compatibility, protection, capacity, cluster order, and recovery for the System.
- Schedule a maintenance window. **Install and apply** reboots nodes one at a time.

### Steps

1. Select **Apply updates…** in the System's **Updates** column or in the **Update readiness** drawer. It appears when updates are available.
2. Choose a mode:
   - **Install only** downloads and installs updates without rebooting nodes. They activate on a later apply.
   - **Install and apply** installs updates and reboots nodes one at a time. VergeOS live-migrates workloads where possible.
3. Optionally, set **Maintenance window start**. Leave it empty to start right after confirmation.
4. Review the **Update-readiness prechecks**. Acknowledge every failing or unknown check under **Acknowledgement required**. Your acknowledgement is recorded in the audit log.
5. Select **Launch update…**, then type the confirmation.

While an update runs, the System's **Updates** column shows **Update in progress** and **Apply updates…** is unavailable. Select **View progress** to follow the action.

### Verify

- The action succeeds in **Operate > Actions**.
- After the next synchronization, the System shows the new version, **Up to date**, and no pending reboot.

### If an update fails

Open the action for the failure details, check the System in VergeOS, and retry from the bulk action or System when the cause is fixed. If the maintenance window has passed on a retry, select **Start now**. VSM cannot roll back a VergeOS update.
