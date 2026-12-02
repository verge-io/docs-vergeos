---
title: Replacement Drive Shows "Device is empty" and Won't Join the vSAN
slug: vsan-replacement-drive-device-empty
author: VergeOS Documentation Team
date: 2026-10-30T00:00:00.000Z
semantic_keywords:
  - vsan drive is offline device is empty need to call formatdevice or newdevice first
  - replacement drive offline won't join vsan after hot swap
  - new drive stays offline after format and initialize
  - troubleshoot replacement drive vsan
  - hot swapped drive not recognized vergeos
use_cases:
  - troubleshoot_replacement_drive_offline
  - detect_hot_swapped_drive
  - complete_vsan_drive_replacement
categories:
  - Troubleshooting
  - vSAN
editor: markdown
dateCreated: 2026-10-30T00:00:00.000Z
description: >-
  After a hot swap, a replacement vSAN drive can stay offline with "Device is
  empty, need to call formatdevice or newdevice first" even after Format and
  Initialize. This article provides step-by-step troubleshooting instructions.
tags:
  - vsan
  - storage
  - drives
  - hot swap
  - drive replacement
  - device is empty
  - troubleshooting
---

# Replacement Drive Shows "Device is empty" and Won't Join the vSAN

## Overview

{% hint style="info" %}
**Key Points**

- This article covers a hot-swapped replacement drive that stays **Offline** with a "Device is empty" message after the normal **Format** and **Initialize** steps.
- This doesn't necessarily mean the replacement drive is bad. A defective or incompatible drive, or one that isn't fully seated, can cause it, but the message can also appear with a good, correctly installed drive.
- Rule out drive compatibility and seating first, then work through the resolution steps in order, keeping the node in Maintenance Mode throughout.
{% endhint %}

## Symptoms

After a hot swap, the replacement drive stays **Offline** and doesn't join the vSAN. Running **Format** and **Initialize** on it doesn't change anything. The drive shows this status:

```
VSAN drive is offline: Device is empty, need to call formatdevice or newdevice first
```

## Before You Begin

- Keep the node in **Maintenance Mode** for the whole procedure, as the drive replacement guide directs.
- Work through the steps in order. Each step rules out a possible cause before you move on to the next one.

{% hint style="warning" %}
**Don't reboot once the drive is Repairing**

If the drive has already entered **Repairing**, don't restart, reset, or power off any node until the replacement drive is **Online**.
{% endhint %}

## Troubleshooting Steps

### Step 1: Refresh the Node's Drive List

On the node's dashboard, click **Refresh** on the left menu, choose **Drives & NICs**, and confirm with **Yes**.

- **If the drive comes online**, the problem is resolved - return to [Replacing a Defective or End-of-life Drive](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/operations/drive-replacement) and continue with the normal replacement procedure.
- **If the drive shows Error or isn't listed at all**, this article doesn't apply. See [When to Contact Support](#when-to-contact-support).
- **If the drive still shows "Device is empty"**, continue to Step 2.

### Step 2: Confirm the Drive Is Compatible

Compare the replacement drive with the drive it replaces. It should match the original drive's interface and performance class, and its capacity should be compatible with the original. It should also be empty.

- **If the drive isn't compatible**, swap it for a compatible drive and start the replacement again from the drive replacement guide.
- **If the drive is compatible**, continue to Step 3.

### Step 3: Confirm the Drive Is Fully Seated

A drive that isn't fully seated in the bay can be detected but not usable. Confirm the drive is fully inserted and its latch is closed. If you're unsure, reseat it.

After reseating, repeat Step 1, then try **Format** and **Initialize** again.

- **If the drive comes online**, the problem is resolved.
- **If the drive still shows "Device is empty"**, continue to Step 4.

### Step 4: Confirm the Cluster Is Ready for a Node Reboot

If the drive is compatible and fully seated, the most likely remaining cause is that the node didn't fully register the hot-swapped drive. A node reboot can clear this.

{% hint style="info" %}
**Why a hot swap may not fully register**

Hot-swap detection depends on the server hardware. The storage controller, the backplane, their firmware, and the server's BIOS or UEFI settings all play a part in telling the operating system that a drive was removed or added. If any part of that chain doesn't fully report the change, the node can see the new drive without being able to use it. A reboot makes the node scan its drives again from the start, which usually clears this. If it happens often, check with your hardware vendor for firmware updates or hot-plug settings for your platform.
{% endhint %}

Before you reboot, confirm that all of the following are true:

- The node is in **Maintenance Mode**.
- All other nodes are online.
- No drive repair is running on another node in the same tier.
- No vSAN tier shows errors other than this drive.

If any of these isn't true, resolve it before you continue. If you can't, contact VergeOS support.

### Step 5: Reboot the Node

Reboot the node from the VergeOS UI (**Reboot** on the node's left menu), not with a hard power-off. Wait for the node to come back online.

The drive may still show the same "Device is empty" message after the reboot. That's expected. Continue to Step 6.

### Step 6: Repeat the Replacement Action

Click **Drives** and repeat the replacement action from the drive replacement guide:

- **Same slot:** Select the new offline drive and run **Format**. Wait for formatting to complete, then run **Initialize**.
- **Different slot:** Select the original missing or offline drive entry and use **Replace**.

{% hint style="danger" %}
**DESTRUCTIVE: Format erases the selected drive**

Before you click **Format**, double-check you've selected the new replacement drive, not a working member of the vSAN. Match the serial number on the drive's dashboard to the label on the new drive.
{% endhint %}

After that, let the full walk and repair start. The drive can show **Repairing** before it becomes **Online**.

## When to Contact Support

Contact VergeOS support and include a system diagnostics report ([Generating System Diagnostics](../troubleshooting/generating-system-diagnostics.md)) if any of the following happen:

- The drive still won't come online after a reboot and a repeated replacement action. At this point, the drive itself may be defective.
- The drive shows **Error** or isn't listed at all.
- You can't meet the conditions in Step 4.

## Additional Resources

- [Replacing a Defective or End-of-life Drive](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/operations/drive-replacement)
- [Nodes Overview](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/system-administration/nodes-overview)
- [Generating System Diagnostics](../troubleshooting/generating-system-diagnostics.md)

