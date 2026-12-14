---
title: "Update VSM on the appliance"
description: "Install a new VSM release on the appliance from Settings or from a VergeIO-signed update bundle."
semantic_keywords:
  - "update VSM appliance"
  - "VSM signed update bundle disconnected"
  - "VSM appliance update recovery"
use_cases:
  - update_from_settings
  - update_with_signed_bundle
  - verify_appliance_update
  - recover_failed_update
tags:
  - vsm
  - appliance
  - updates
  - upgrade
  - air-gapped
  - signed-bundle
categories:
  - VSM
  - Appliance
---

# Update VSM on the appliance

Install a new VSM release on the appliance. This updates VSM services and the appliance management tools. Debian security packages are updated separately; see [Maintain the appliance operating system](os-maintenance.md).

Updates arrive as a VergeIO-signed bundle, `vsm-update-<version>.tar.gz`. The appliance checks the signature and every payload digest before it installs anything; a matching transfer checksum alone is not enough. It also checks the release date against your license. A perpetual license keeps running after maintenance lapses, but a release published after your update entitlement ends needs a renewal.

**Applies to:** Appliance

**Required role:** Platform administrator at global scope for **Settings > Updates**. Console or SSH access to the appliance for a signed bundle.

## Before you begin

- Read the release notes and confirm compatibility, including [supported VergeOS versions](../../plan-and-deploy/implementation-guide/supported-versions.md).
- In **Settings > License**, check **Updates and support through**.
- Schedule a maintenance window. VSM is unavailable while services restart. Managed Systems keep running.
- Keep a recent [off-appliance backup](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md) and a hypervisor snapshot or full-disk backup of the VM.
- If VSM shows **Appliance restart required**, finish the previous operating system update first: in the console, open **OS security updates**, press **r**, and type `REBOOT`. Wait up to ten minutes for verification. VSM does not install an application update until this is done, and it keeps any update you already downloaded.

## Update from Settings (connected appliance)

Use this procedure when the appliance can reach the VSM release service directly or through the [outbound proxy](outbound-proxy.md). The appliance needs HTTPS access to `vsm-lic.vergeos.com` to discover releases and to `charts.vergeos.com` to download them. No registry credentials are needed. Releases before 1.1.1 use `licensing.verge-demo.com` and `dl.vergeos-demo.com` instead, so allow both sets of hosts until the appliance runs 1.1.1 or later.

1. Open **Settings > Updates**. Check the **Installed version** and **Last successful check**. Select **Check for updates** to refresh the list. **Daily Internet checks** must be on to check or download. A failed check does not mean VSM is current.
2. In **Available releases**, select **Download** for a compatible release and confirm. The appliance downloads and verifies the signed bundle. Downloading does not install it.
3. In **Verified update**, select **Review installation**. Read the notice, turn on **I understand and confirm this operation**, and select **Confirm**. VSM creates a pre-update backup, then imports images and upgrades the database and services.
4. Keep the appliance powered on. The page reconnects while VSM restarts and shows the result. Closing the browser does not cancel the update; reopen **Settings > Updates** to see it.

Only one update can be pending at a time. If you don't confirm a request within five minutes, it expires; review it again.

By default, only production releases are offered. To test release candidates in a lab, turn on **Subscribe to beta updates**. Release candidates are not for production systems. Turning the subscription off removes downloaded beta offers but never downgrades an installed release candidate; it stays until a newer production release is available.

## Update with a signed bundle (disconnected appliance)

1. On a connected machine, download `https://charts.vergeos.com/bundles/<version>/vsm-update-<version>.tar.gz`, and copy it to the appliance.
2. Open **Application update** in the console menu and enter the bundle path, or run:

   ```bash
   sudo vsm-update /path/to/vsm-update-<version>.tar.gz
   ```

3. Wait for the pre-update backup, image import, database migration, service upgrade, and health check to finish.

## Verify

- **Settings > Updates** shows the new **Installed version**, and **Latest operation** reports that the update completed.
- Complete the [post-update checks](../../automate-protect-and-extend/backup-and-dr/backup-and-recovery.md#after-an-upgrade).

## Undo or recover

Database migrations are forward-only. There is no in-place downgrade. To return to an earlier version, [restore the pre-update backup](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md#restore-a-backup) into an appliance running that version. An interrupted update is reported as needing investigation and is never replayed automatically.

| Result | What it means and what to do |
| --- | --- |
| `update_entitlement_lapsed`, `update_not_entitled_or_unavailable`, or **Update eligibility could not be verified** | Review **Settings > License**. Install a renewal, or choose a release your license already covers. |
| `update refused [bundle_not_newer]` or `update refused [bundle_version_unsupported]` in the console | The bundle is not newer than the installed version, or it is not a release version. Nothing changed. Use a newer bundle. |
| Signature or digest error, or `bundle_invalid` | The bundle was not installed. Download it again from a trusted source. |
| `pre_update_backup_failed` | The required backup failed, so the update did not start. Check free disk space and the backup logs, fix the cause, and try again. |
| `os_reboot_required` or another operating system recovery requirement | Finish the operating system restart and verification described in [Before you begin](#before-you-begin), then select **Review installation** again. |
| `proxy_authentication_failed`, `update_tls_verification_failed`, `catalog_unavailable`, or `download_unavailable` | Check **Settings > Outbound proxy**, the outbound trusted CAs, and network access, then try again. |
| `maintenance_busy` | Another maintenance operation, such as an operating system update, is running. Try again when it finishes. |
| `update_failed_restore_may_be_required` | Review the appliance console. You may need to restore the pre-update backup. |
