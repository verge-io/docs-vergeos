---
title: >-
  Repeating "Error collapse file ... Operation not permitted" After Upgrading
  to 26.2
slug: vsan-error-collapse-file-operation-not-permitted
author: VergeOS Documentation Team
date: 2026-11-10T00:00:00.000Z
semantic_keywords:
  - ybvsan error collapse file operation not permitted
  - collapse file eperm repeating log after upgrade
  - main dashboard error logs alert email every minute after upgrade
  - rolling upgrade 26.2 node log errors efidisk nvram
  - get path from inode vsan diagnostics
use_cases:
  - troubleshoot_collapse_file_errors_after_upgrade
  - identify_vm_from_inode
  - quiet_repeating_log_alerts
categories:
  - Troubleshooting
  - vSAN
editor: markdown
dateCreated: 2026-11-10T00:00:00.000Z
description: >-
  After a rolling upgrade to 26.2, one node can log "Error collapse file <ino>: (1) Operation not permitted" every few seconds. It isn't data loss. Here is how to find the affected VMs and get the messages cleared.
tags:
  - vsan
  - storage
  - upgrade
  - logs
  - subscriptions
  - troubleshooting
---

# Repeating "Error collapse file ... Operation not permitted" After Upgrading to 26.2

After a rolling upgrade to 26.2, one node starts logging a vSAN collapse error every 10 to 15 seconds and doesn't stop. If you have a subscription on Main Dashboard log errors, it sends an alert about every minute. Your data is safe. The message points to a few small VM disk files that need a short cleanup.

## Overview

{% hint style="info" %}
**Key Points**

- This is a known side effect of the rolling upgrade to 26.2, and it isn't data loss.
- It's fixed in VergeOS 26.2.3. Until you're on 26.2.3, use the steps below.
- The same few inode numbers repeat, on one node (sometimes more than one).
- You can find the affected VMs yourself. Clearing the messages takes a short cleanup step that VergeOS Support does with you on a remote session.
- Raise the subscription **Throttle** to quiet the alert emails until then.
{% endhint %}

## Symptoms

The node's logs repeat lines like this, with the same small set of inode numbers:

```
ybvsan: Error collapse file <ino>: (1) Operation not permitted
```

The messages started right after the upgrade. Everything else looks healthy: all nodes are online, every vSAN tier shows **Redundant**, no drives are offline, and **Repairs** is 0.

{% hint style="info" %}
**Not the same message**

`Error collapse file <ino>: (16) Device or resource busy` is a different event. It shows up once, clears on its own, and needs no action.
{% endhint %}

## Why It Happens

During a rolling upgrade, VMs live-migrate off each node before it restarts. If a VM moves before pending writes to some of its small disk files finish (usually an EFI/NVRAM disk), the node it left keeps retrying that work and gets `Operation not permitted` each time. Which nodes log it depends on which VMs they were running when the upgrade started.

## Find the Affected VMs

Work through the inodes one at a time.

1. **Note the inode and the node.** Each log row gives the inode number, and the row's source is the node that's logging it. Write down every distinct inode. See [System Logs](../troubleshooting/system-logs.md) for where to find them.
2. **Find the file.** Go to **System** → **vSAN Diagnostics**, set **Query** to **Get Path from Inode**, enter the inode number, and click **Send**. The result is usually a small NVRAM or EFI disk, for example `/vol/db/v4.files/efidisk_719.nvram`. See the [vSAN Diagnostics Guide](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/storage/vsan-diagnostics) for more on this query.
3. **Find the VM.** Open each candidate VM's **Drives** list and match the file name in the **Media File** column.
4. **Move the VM back.** Live-migrate that VM to the node that's logging the error, using **Specific Node** as the target (see [Live Migrations](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/live-migrations)). Wait for the migration to finish.

Moving the VM back lets the pending write finish, but it may not stop the messages by itself. If the inode is still logging after the migration, open a support ticket with your list of inodes and the node name, and schedule a remote session. A VergeOS Support engineer finishes the cleanup live on that node during the call, one inode at a time, and the logs go quiet once the last one is done.

## Quiet the Alert Emails in the Meantime

If a subscription is emailing you about these log errors, raise its **Throttle**. Go to **System** → **Subscriptions**, edit the subscription that covers Main Dashboard log errors, and set **Throttle** to the number of minutes you want between alerts. Throttle applies to On-Demand subscriptions only. See [Creating Subscriptions](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/system-administration/subscriptions-overview) for details.

Set it back after the cleanup so you don't miss new errors.

## When to Contact Support

Contact VergeOS support, and include a system diagnostics report ([Generating System Diagnostics](../troubleshooting/generating-system-diagnostics.md)), if:

- An inode keeps logging after you've moved its VM back to the logging node.
- Any tier shows **Repairs** above 0, or **Redundant** unchecked, alongside these messages.
- The node is logging other storage errors at the same time.

## Additional Resources

- [vSAN Diagnostics Guide](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/storage/vsan-diagnostics)
- [Live Migrations](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/live-migrations)
- [Creating Subscriptions](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/system-administration/subscriptions-overview)
- [Understanding vSAN Tier Status/Journal Walks](understanding-journal-walks-and-vsan-tier-status.md)
- [Updating the VergeOS System](../system-administration/updating-vergeos-system.md)

---

{% hint style="info" %}
**Document Information**

- Last Updated: 2026-11-10
- Applies to: VergeOS 26.2 before 26.2.3 (rolling upgrades from 26.1)
- Fixed in: VergeOS 26.2.3
{% endhint %}
