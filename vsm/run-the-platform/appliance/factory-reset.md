---
title: "Factory reset"
description: "Erase VSM application state and provision a new installation on the appliance for an intentional rebuild or supported recovery."
semantic_keywords:
  - "VSM appliance factory reset"
  - "erase VSM application state rebuild"
  - "factory reset what is kept erased"
use_cases:
  - factory_reset_appliance
  - rebuild_vsm_installation
  - recover_from_failed_reset
tags:
  - vsm
  - appliance
  - factory-reset
  - recovery
  - rebuild
categories:
  - VSM
  - Appliance
---

# Factory reset

Factory reset erases VSM application state and provisions a new VSM installation with the software version already installed.

{% hint style="warning" %}
Factory reset is not a troubleshooting step. Use it only for an intentional rebuild, or for recovery after you review the situation with support. To recover existing VSM data, [restore a backup](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md#restore-a-backup) instead.
{% endhint %}

**Applies to:** Appliance

**Required role:** Console access to the appliance

## What reset erases and keeps

| Erased | Kept |
| --- | --- |
| VSM accounts, managed System credentials, licenses, inventory, workflow state, audit history, telemetry, local backups, the VSM TLS certificate, and support archives | Network settings, first-boot answers, operating system accounts and passwords, SSH keys, k3s, installed images, and outbound proxy and CA settings |

Reset does not restore an earlier VSM version, repair the operating system, or securely erase the disk. Managed Systems keep running. Operations VSM already sent to a System are not canceled, and Systems keep forwarding logs to the appliance address.

## Before you begin

- Copy the backups and diagnostics you need off the appliance, and confirm you can open them. There is no undo.
- Make sure no support bundle is being collected and no update is running. Reset refuses to start while either is in progress; try again when it finishes.

## Steps

1. In the appliance console, choose **Factory reset**, and type `RESET`. Or, as the operating system administrator, run:

   ```bash
   sudo vsm-factory-reset --confirm RESET
   ```

2. Watch the console. It shows cleanup, then first-boot provisioning.
3. When provisioning finishes, open the VSM URL and create a new `vsmadmin` password.

## Verify

- You can sign in as `vsmadmin`, and **Manage > Systems** is empty.
- [Install the license](../system-administration/license.md) again and [onboard your Systems](../system-administration/onboard-a-system.md) again.

## If reset fails

- If reset stops before it removes files, fix the reported error and run the command again.
- If provisioning fails after cleanup, review `/var/lib/vsm/firstboot.log`, then run `sudo /usr/local/bin/vsm-firstboot.sh` to resume.
- If reset reports a missing or invalid proxy configuration, repair the proxy from the console **Identity, TLS and proxy** menu first.
