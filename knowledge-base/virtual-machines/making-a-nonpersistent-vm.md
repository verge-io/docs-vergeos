---
title: Making a Non-Persistent VM
slug: making-a-nonpersistent-vm
author: VergeOS Documentation Team
date: 2023-01-24T19:25:26.189Z
semantic_keywords:
  - non-persistent vm revert reboot vdi
  - non-persistent disk media type clone
  - virtual desktop infrastructure reset
use_cases:
  - create_non_persistent_vm
  - configure_vdi_reset_on_reboot
  - clone_disk_as_non_persistent
categories:
  - VM
editor: markdown
dateCreated: 2022-09-16T15:26:27.931Z
description: >-
  How to create a non-persistent virtual machine in VergeOS that reverts to its
  original state after each reboot, ideal for VDI environments.
tags:
  - vm
  - persistent
  - non persistent
---

# Making a Non-Persistent VM

A Non-Persistent VM reverts to its original state after a reboot, discarding any changes made during the session. This is useful for VDI (Virtual Desktop Infrastructure) environments where the system should reset after each use.

## Steps to Create a Non-Persistent VM:

1. Navigate to the **VM dashboard**.
2. Shutdown the VM by selecting **Actions > Power Off** or using the **Power button**:

{% hint style="info" %}
This ensures the data is in a good state for cloning.
{% endhint %}

3. Click the **Copy** button next to the main disk on the VM. ![nonpersistent-2.png](../.gitbook/assets/non-persistent-copy.png)
4. Change the **Media Type** to **Non-Persistent** and click **Submit** at the bottom.
5. Click the **Edit** icon ![edit icon pencil](../.gitbook/assets/edit-icon-pencil.png) for the original **Disk Media Type**.

{% hint style="info" %}
The new disk will show a **Media Type** of **Non-Persistent**. Any changes made to this disk will be reverted upon a reboot of the VM.
{% endhint %}

6. Uncheck the **Enabled** checkbox.
7. Start the VM by selecting **Power On** from the left-hand menu or clicking the **Play button**:

This will boot the VM using the non-persistent drive. The drive is fully writable during the session, but all changes will be discarded upon reboot, reverting the VM back to its original state.

{% hint style="warning" %}
**Do not delete the original disk. It will not take up additional space due to Deduplication.**
{% endhint %}

{% hint style="info" %}
A Non-Persistent drive always reverts to its original state; later changes to the original disk are not applied to it. To keep many VMs on a golden image that you can update centrally, create the VMs from a VM recipe. See [Update a Golden Image Centrally with a VM Recipe](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/sharing-data-between-vms#update-a-golden-image-centrally-with-a-vm-recipe).
{% endhint %}

***

{% hint style="info" %}
**Document Information**

* Last Updated: 2024-08-29
* vergeOS Version: 4.12.6
{% endhint %}
