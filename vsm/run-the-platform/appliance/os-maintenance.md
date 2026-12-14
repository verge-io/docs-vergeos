---
title: "Maintain the appliance operating system"
description: "How the appliance installs Debian security updates, and how to review, apply, and recover operating system maintenance."
semantic_keywords:
  - "VSM appliance Debian security updates"
  - "appliance operating system recovery point"
  - "recover failed appliance OS update"
  - "appliance restart required VSM"
use_cases:
  - apply_os_security_updates
  - change_os_update_mode
  - restart_appliance
  - recover_failed_os_update
tags:
  - vsm
  - appliance
  - os-updates
  - debian
  - security-updates
  - recovery
  - btrfs
categories:
  - VSM
  - Appliance
---

# Maintain the appliance operating system

The appliance checks for Debian security updates from `trixie-security` every day and, by default, installs them automatically. It never performs a distribution upgrade, and automatic installation never restarts the appliance. Package scripts can restart individual services.

Operating system maintenance is separate from VSM application updates. To update VSM itself, see [Update VSM on the appliance](updates.md). Operating system security updates do not require a license entitlement.

**Applies to:** Appliance

**Required role:** Console access to the appliance. Platform administrator at global scope to review operating system status in VSM.

## How recovery works

Current appliance media keeps the operating system (a 12 GiB Btrfs partition) separate from application data (an ext4 partition). Before each security update that installs packages, the appliance creates a recovery point of the operating system. The recovery point holds the kernel, initramfs, modules, operating system configuration, and the package database. Application data, including k3s, the VSM database, telemetry, logs, and the installation identity, stays on the data partition and is not rolled back.

- A new appliance has no recovery point until its first security update installs packages. Ordinary restarts do not create recovery points.
- After an update, the appliance restarts into the new operating system as a trial. It checks mounts, package state, k3s, and VSM for up to ten minutes. If the trial fails, it restarts into the previous operating system. If that recovery also fails, it stops and waits for an operator.
- After a successful recovery, the failed package versions are blocked from installing again until you explicitly retry them.
- For five seconds at boot, the boot menu offers **Current appliance OS**, **Recover previous appliance OS**, and **Recovery console**. **Recovery console** starts emergency mode without starting VSM.

Recovery does not:

- undo a VSM database migration or restore an older k3s datastore;
- repair firmware, EFI, or GRUB damage, or loss of the disk;
- let you downgrade VSM. Application updates and factory resets invalidate older recovery points.

Hangs that never trigger a reset may need you to reset the VM from the hypervisor. GRUB and shim packages are held back from automatic updates; they show as held back and need support review.

Console access, including the boot menu and recovery console, gives root access. Control who can open the hypervisor and serial consoles.

## Before you begin

- Keep a recent [off-appliance VSM backup](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md) and a usable hypervisor snapshot or full-disk backup of the VM. A VSM backup cannot repair a damaged kernel, root filesystem, or bootloader.
- Keep the VM console reachable and schedule a maintenance window. VSM can be unavailable while packages install or the appliance restarts. Managed Systems keep running.
- Make sure the appliance can reach the Debian repositories, directly or through the [outbound proxy](outbound-proxy.md). An offline or stale check does not mean the operating system is up to date.

## Check, apply, or change the mode

1. Open **OS security updates** in the appliance console. Review the mode, the last successful check, pending security updates, held-back packages, services waiting for a restart, and recovery status.
2. Press **c** to check now. If the check fails, fix the reported network, repository, or package problem before you apply updates.
3. To change the mode, press **m** and confirm.
   - **Automatic** installs eligible security updates on the daily schedule.
   - **Manual** keeps daily checks, but you start each installation.

   The mode persists across restarts and updates. Changing it does not interrupt an installation that is already running.
4. To install now in either mode, press **a**, review the package list, and confirm. Keep the appliance powered on.

{% hint style="warning" %}
Do not change the package policy to force held-back packages to install. Contact support instead.
{% endhint %}

Operating system maintenance and VSM application updates cannot run at the same time. If the console reports that maintenance is busy, wait for the running operation to finish, then try again.

## Restart and verify

1. When VSM shows **Appliance restart required**, wait for your maintenance window. Open **OS security updates** in the console, press **r**, and type `REBOOT`.
2. Wait for the console and VSM to return.
   - **Verifying appliance after restart** means the status service has not yet seen the new boot. This takes about two minutes.
   - **Verifying OS recovery health** can take up to ten minutes.

   Neither message asks you to restart again.
3. Sign in to VSM and open **Settings > Health & diagnostics**. Confirm the operating system status is current, shows the expected result, and no longer requires a restart. Confirm that managed Systems synchronize and that metrics and logs resume.

If **Appliance OS update check needs attention** appears, the last package check failed. Restarting does not clear it. Fix network or proxy access, then press **c** in **OS security updates**. A successful check clears the message.

## Recover from a failed operating system update

Identify the outcome in **OS security updates** before you try another update:

- **Previous OS restored (`recovered`):** The appliance passed health checks after it returned to the previous operating system. The failed package versions stay blocked, and **a** (Apply) does not install them. After you review the failure with support, press **c** to refresh the package plan, then press **t**, review the packages, and type `RETRY`.
- **Recovery still verifying (`trial` or `fallback`):** Wait up to ten minutes. If verification does not finish, contact support.
- **Recovery required, or an update failed or was interrupted:** Recover before you install again. A failed installation cannot prove that the operating system is unchanged. If a recovery point is available, press **b**, review it, and type `ROLLBACK`. The appliance restarts into the previous operating system. If no recovery point is available or recovery fails, restore the VM from your hypervisor backup (next section).

**Check** only refreshes package status. It does not cancel a pending recovery. Do not edit recovery state files, clear blocked packages by hand, or apply repeatedly to get past a refusal.

### Restore from a hypervisor backup

Use this when local recovery is unavailable, or the disk or bootloader is damaged.

1. Power off the VM from the hypervisor.
2. Restore the VM from the snapshot or full-disk backup taken before the update.
3. Start the VM. Verify the console, the address and DNS, VSM sign-in, the installation identity, and that managed Systems synchronize.
4. Set the update mode to **Manual** while you investigate, so the same package change does not install again.

VSM changes made after the backup are lost.
