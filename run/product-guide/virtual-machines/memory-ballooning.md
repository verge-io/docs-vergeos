---
title: "Memory Ballooning"
description: "Reclaim RAM from a running virtual machine, and give it back, with memory ballooning and the Min RAM setting."
semantic_keywords:
  - "memory ballooning reclaim RAM running VM"
  - "RAM Adjustment Ballooning Min RAM setting"
  - "guest balloon driver virtio_balloon VirtIO-Win"
  - "Guest Balloon Driver Not Detected alarm"
  - "balloon target running RAM cluster RAM meter"
use_cases:
  - enable_memory_ballooning
  - reclaim_ram_from_running_vm
  - return_ram_to_ballooned_vm
  - install_guest_balloon_driver
  - troubleshoot_memory_ballooning
tags:
  - virtual-machines
  - ram
  - memory
  - ballooning
  - configuration
categories:
  - Virtual Machines
---

# Memory Ballooning

This guide tells how to use memory ballooning to reclaim RAM from a running virtual machine (VM), and how to give the RAM back.

{% hint style="info" %}
Memory ballooning is available in VergeOS 27.1 and later.
{% endhint %}

## Overview

Memory ballooning is a memory management feature that allows the VergeOS system to temporarily recover unused RAM from guest operating systems through a balloon driver running inside the VM. The reclaimed memory can then be redistributed to other VMs or host processes experiencing memory demand.

To use ballooning, you must set the **RAM Adjustment** option on the VM to ***Ballooning***. You can set this option only when the VM is powered off.  When the VM is powered on again, ballooning is then controlled using the virtual machine's **Min RAM** setting: 

- When you **lower** **Min RAM**, the balloon driver reduces the guest's memory toward the new value. The host reclaims the memory that the guest releases.
- When you **raise** **Min RAM**, the balloon driver gives memory back to the guest, up to the VM's **RAM** value.

VergeOS sends a change to **Min RAM** to the running VM immediately.

{% hint style="info" %}
**The guest releases only RAM that it can give up**

When you lower **Min RAM**, the balloon driver can reclaim only memory that the guest OS is not using or can free. If the guest needs the memory for its kernel and applications, it can release only part of the requested amount, or none of it. The VM's actual RAM then stays above **Min RAM**. 
{% endhint %}



### How a ballooned VM uses RAM

- **At power on:** VergeOS provisions the VM with its full **RAM** value, the same as for any VM. The balloon driver then reduces the guest's memory to **Min RAM**. The VM stays at **Min RAM** until you change the value.
- **Min RAM default:** When you select ***Ballooning***, **Min RAM** is equal to the **RAM** value. The VM does not release memory until you lower **Min RAM**.
- **Maximum:** **Min RAM** cannot be more than the **RAM** value. Ballooning cannot give a VM more RAM than its **RAM** value. To give a VM more RAM, power it off and increase **RAM**, or use [hot-plug RAM](hot-plug-ram.md) instead.

**Example:** A VM has **RAM** set to 16 GB.

| You set **Min RAM** to | Result |
| ---------------------- | ------ |
| 16 GB (default) | The guest uses all 16 GB. The host reclaims no memory. |
| 8 GB | The balloon driver reduces the guest to 8 GB. The host reclaims 8 GB. |
| 12 GB (after 8 GB) | The balloon driver gives 4 GB back to the guest. The guest has 12 GB. |

This example assumes that the guest has at least 8 GB of memory that it can release. If it does not, the host reclaims less.

### Capacity planning and the cluster RAM meter

The cluster RAM meter, and VM placement, count the **full RAM value** of a ballooned VM, not its current balloon level. For example, a VM with **RAM** set to 8 GB and ballooned down to 2 GB adds 8 GB to the cluster's used RAM.

This is because the VM gets its full **RAM** value every time it powers on. The meter shows capacity that a power-on can  actually use.

{% hint style="info" %}
Ballooning does not increase the capacity that is available to power on more VMs. It reduces how much physical memory a running VM uses on its host when host memory is scarce.
{% endhint %}

### Limits

- A VM can use either memory ballooning or RAM hot-plug. It cannot use both at the same time. For a comparison of the two options, see [Hot-Plug RAM vs. Memory Ballooning](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/hotplug-ram-vs-ballooning).
- The guest OS must have a working balloon driver. See [Guest OS requirements](#guest-os-requirements).
- **Min RAM** must be a whole number. <!-- VERIFY: unit (MB or GB, or follows the RAM unit selection) -->
- Special service VMs, such as the NAS service VM, cannot use ballooning. The VM form does not show the option for these VMs, and the API rejects the setting.

### What happens after a migration, power cycle, or clone

- **Live migration:** The VM keeps its current balloon level on the destination node.
- **Power cycle:** The VM powers on with its full **RAM** value. The balloon driver then reduces the guest to **Min RAM** again.
- **Clone:** The clone gets the same **RAM Adjustment** setting as the source VM.

### How Min RAM follows the RAM setting

- After you change **Min RAM**, it is independent of the **RAM** value.
- If you lower **RAM** to a value below **Min RAM**, VergeOS lowers **Min RAM** to the same value.
- **Min RAM** applies only when **RAM Adjustment** is ***Ballooning***. If you change **RAM Adjustment** to ***None*** or ***Hotplug DIMMs*** and later back to ***Ballooning***, **Min RAM** is reset to equal the **RAM** value.

## Cautions

{% hint style="danger" %}
**Do not set Min RAM below what the guest needs**

If you set **Min RAM** lower than the memory that the guest OS and its applications need, the guest can crash. Before you lower **Min RAM** on a running VM, check the free memory inside the guest OS. Leave a margin for normal increases in memory use.
{% endhint %}

{% hint style="warning" %}
**Other cautions**

- **Performance:** A guest with less memory has less memory for its file cache, and can start to use its swap file. Performance can decrease even when the guest does not crash. Monitor the workload after you lower **Min RAM**.
- **Windows paging:** Windows does not reduce its total memory when the balloon takes memory. If you lower **Min RAM** by a large amount at one time, Windows can move application memory to its page file, and the VM can become slow. Lower **Min RAM** in steps of 1–2 GB.
- **Balloon driver:** Without a working balloon driver, the guest does not release memory and VergeOS shows an alarm. See [Guest balloon driver status](#guest-balloon-driver-status).
- **Capacity:** Reclaimed memory does not show as free capacity in the cluster RAM meter, and it does not let you power on more VMs. Plan capacity on the full **RAM** value of each VM.
- **Changes after you lower RAM:** If you lower **RAM**, **Min RAM** can also go down. Check **Min RAM** after you change **RAM** on a ballooned VM.
{% endhint %}

## Guest OS requirements

The guest OS must have a balloon driver that is installed and running.

- **Linux:** The `virtio_balloon` driver is included in standard distribution kernels and loads automatically. To make sure that it is loaded, run `lsmod | grep virtio_balloon`.
- **Windows:** Install the VirtIO balloon driver and the Balloon service from the [VirtIO-Win drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso). To install the service, run `blnsvr.exe -i` from the VirtIO-Win ISO. The driver alone can reclaim and return memory, but without the service the guest does not report its memory statistics. <!-- VERIFY: does VergeOS driver detection (pending -> confirmed) need the service, or only the driver? -->

Test ballooning with your guest OS and applications before you use it on a production VM.

### What the guest OS shows

When the balloon driver takes memory, the guest does not show that memory as used. How the guest reports it depends on the OS:

- **Linux:** The guest's total memory goes down. The driver removes the balloon memory from `MemTotal` in `/proc/meminfo` and from `total` in `free -h`. For example, a VM with **RAM** set to 16 GB and **Min RAM** set to 8 GB shows a total of approximately 8 GB, slightly less because the kernel reserves some memory. Linux does this so that applications and the kernel see only the memory that they can actually use. Newer kernels also show the memory that the driver holds on a `Balloon:` line in `/proc/meminfo`. When you raise **Min RAM**, the total goes up again without a restart.
- **Windows:** The guest's total memory does not change. The balloon memory shows as **In use** in Task Manager, as part of the **Non-paged pool**. It does not show under any process. For example, a VM with **RAM** set to 16 GB and **Min RAM** set to 8 GB still shows 16 GB total, and **In use** includes the 8 GB that the balloon holds.

### Guest balloon driver status

VergeOS tracks whether the balloon driver in the guest is working:

1. When a ballooned VM powers on, the driver status is pending.
2. When the guest balloon driver sends its first report, the status changes to confirmed.
3. If no driver reports, VergeOS shows a **Guest Balloon Driver Not Detected** alarm. The alarm includes instructions to install the driver.

The alarm clears automatically when the driver reports, or when the VM is powered off. You can also acknowledge the alarm.

If the driver stops working after it was confirmed, and the guest takes memory back without a change to **Min RAM**, VergeOS shows the alarm again.

The RAM that VergeOS shows for a running ballooned VM is the amount that the guest actually reports, not the requested **Min RAM** value. <!-- VERIFY: UI label for this value on the VM dashboard (API field: running_ram) -->

## Allow memory ballooning on a VM

Do this procedure one time for each VM. You must power off the VM first.

1. Power off the VM.
2. From the VM dashboard, click **Edit** on the left menu.
3. Go to the **Advanced** section of the VM settings.
4. Set **RAM Adjustment** to ***Ballooning***.
5. Click **Submit**.
6. Power on the VM.
7. Make sure that the guest balloon driver is working. If VergeOS shows a **Guest Balloon Driver Not Detected** alarm, install the driver. See [Guest OS requirements](#guest-os-requirements).

**Min RAM** is equal to the **RAM** value until you change it, so the VM does not release memory yet.

## Reclaim RAM from a running VM

1. In the guest OS, check how much memory is in use. For example:
    - **Linux:** `free -h`
    - **Windows:** Task Manager > **Performance** > **Memory**
2. From the VM dashboard, click **Edit** on the left menu.
3. Decrease the value in the **Min RAM** field. Keep the value above the memory that the guest needs, with a margin. On Windows guests, decrease **Min RAM** in steps of 1–2 GB. <!-- VERIFY: location of the Min RAM field in the edit form -->
4. Click **Submit**. The balloon driver starts to reduce the guest's memory immediately. The guest releases only memory that it can give up, so the VM's RAM might decrease by less than the full amount. VergeOS records the change in the VM's logs, for example: `RAM balloon target set to <N> MB (waiting for guest)`.
5. Monitor the guest and its applications for memory pressure.

## Give RAM back to a running VM

1. From the VM dashboard, click **Edit** on the left menu.
2. Increase the value in the **Min RAM** field. The value cannot be more than the **RAM** value.
3. Click **Submit**. The balloon driver gives the memory back to the guest immediately.

To give the guest its full RAM, set **Min RAM** equal to **RAM**.

## View Min RAM for all VMs

The VMs list has a **Min RAM** column that is hidden by default. Show this column to see the **Min RAM** value of all VMs. <!-- VERIFY: steps to show a hidden column -->

## Adjust Min RAM with the API

You can change **Min RAM** through the API, the same as other VM fields. The API rejects ballooning for special service VMs, such as the NAS service VM.

<!-- VERIFY: API field names for RAM Adjustment and Min RAM; add an example request -->

## Troubleshooting

### A Guest Balloon Driver Not Detected alarm appears

**Cause:** The guest OS did not report a working balloon driver.

**Fix:**

1. Install or enable the balloon driver in the guest OS. See [Guest OS requirements](#guest-os-requirements).
2. Wait for the driver to report. The alarm clears automatically.

If you cannot install a balloon driver in this guest OS, power off the VM and set **RAM Adjustment** to ***None***.

### The VM's RAM does not decrease, or decreases only partly, after I lower Min RAM

**Cause:** One of these:

- The guest does not have enough unused memory to release. The guest releases only memory that it can give up, so it can stop above **Min RAM**.
- The balloon driver did not release the memory. The VM log shows `RAM balloon target set to <N> MB (waiting for guest)` until the guest responds.

**Fix:**

- Check the memory use in the guest OS. If the guest needs the memory, it is not available to reclaim. Stop unnecessary applications in the guest, or keep **Min RAM** at a higher value.

- Look for a **Guest Balloon Driver Not Detected** alarm. If there is one, install or fix the balloon driver.
- On Linux, make sure that the `virtio_balloon` driver is loaded with `lsmod | grep virtio_balloon`.
- The system log shows a `BALLOON_CHANGE` event when the guest changes its memory. <!-- VERIFY: which log (node/system log vs. VM log) -->

### The guest crashed or became slow after I lowered Min RAM

**Cause:** **Min RAM** is lower than the memory that the guest OS and its applications need.

**Fix:**

1. Increase **Min RAM**. The memory is given back to the guest immediately.
2. If the guest crashed, power cycle the VM. The VM powers on with its full **RAM** value and then reduces to **Min RAM** again, so increase **Min RAM** first.
3. Before you lower **Min RAM** again, check the memory use in the guest and keep a margin.

### The VM took memory back and the alarm appeared again

**Cause:** The balloon driver stopped working after it was confirmed, and the guest took back memory on its own.

**Fix:** Restart or reinstall the balloon driver in the guest OS. The alarm clears when the driver reports again.

### The Ballooning option or Min RAM field does not show

**Cause:** One of these:

- The VM is a special service VM, such as the NAS service VM. These VMs cannot use ballooning.
- **RAM Adjustment** is not set to ***Ballooning***. **Min RAM** shows only for ballooned VMs.
- The VergeOS system is running a version older than 27.1

**Fix:** For a standard VM, power off the VM and set **RAM Adjustment** to ***Ballooning***.

### Min RAM changed without my change

**Cause:** One of these:

- You lowered **RAM** below **Min RAM**. VergeOS lowers **Min RAM** to match.
- You changed **RAM Adjustment** away from ***Ballooning*** and back. **Min RAM** is reset to equal **RAM**.

**Fix:** Set **Min RAM** to the value that you want.

### The cluster RAM meter does not show the reclaimed memory as free

**Cause:** This is expected behavior. The meter counts the full **RAM** value of each ballooned VM, because the VM gets its full **RAM** at each power on.

**Fix:** None. Plan capacity on the full **RAM** value of each VM.

## Related pages

- [Hot-Plug RAM vs. Memory Ballooning](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/hotplug-ram-vs-ballooning)
- [Hot-Plug RAM on a Running VM](hot-plug-ram.md)
- [Virtual Machine Fields](vm-field-descriptions.md)
- [Alarms](../operations/alarms.md)
- [Cluster Settings](../system/cluster-settings.md)
