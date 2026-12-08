---
title: "Hot-Plug RAM on a Running VM"
description: "Add RAM to a running virtual machine without a power cycle by setting RAM Adjustment to Hotplug DIMMs."
semantic_keywords:
  - "hot-plug RAM running VM no power cycle"
  - "RAM Adjustment Hotplug DIMMs setting"
  - "hot add memory virtual machine VergeOS"
  - "AdjustRAM API action task"
  - "DIMM size increment full multiples"
use_cases:
  - enable_ram_hotplug
  - add_ram_to_running_vm
  - reduce_vm_ram
  - automate_ram_adjustment
  - troubleshoot_ram_hotplug
tags:
  - virtual-machines
  - ram
  - memory
  - hot-plug
  - configuration
categories:
  - Virtual Machines
---

# Hot-Plug RAM on a Running VM

This guide tells how to add RAM to a running virtual machine (VM) without a power cycle.

{% hint style="info" %}
RAM hot-plug is available in VergeOS 27.1 and later.
{% endhint %}

## Overview

When you hot-plug RAM, VergeOS adds virtual memory modules (DIMMs) to the VM while it runs. The guest OS sees the new memory and starts to use it. You do not stop the VM or its applications.

To use RAM hot-plug, you must set the **RAM Adjustment** option on the VM to ***Hotplug DIMMs***. You can set this option only when the VM is powered off.

### How the DIMM size is calculated

VergeOS adds RAM in full DIMMs. Each DIMM is the same size as the VM's initial RAM.

On a running VM, you must enter a **RAM** value that is a full multiple of the DIMM size. If you enter a value that is not a full multiple, the UI does not accept it.

**Example:** A VM **starts with 8 GB of RAM**. The DIMM size is 8 GB.

| You set **RAM** to | Result |
| ------------------ | ------ |
| 16 GB | VergeOS adds 1 DIMM. The VM has 16 GB. |
| 24 GB | VergeOS adds 2 DIMMs. The VM has 24 GB. |
| 12 GB | Not accepted. 12 GB is not a full multiple of 8 GB. Enter 16 GB instead. |

{% hint style="info" %}
Because the DIMM size is the VM's initial RAM, a large VM grows in large steps. For example, a 64 GB VM can grow only to 128 GB, 192 GB, and so on. To give a VM an amount that is not a full DIMM multiple, power off the VM, set the **RAM** value, and power on the VM.
{% endhint %}

### Limits

- You can only **add** RAM with hot-plug. To remove or reduce RAM, you must power cycle the VM. See [Reduce RAM on a VM](#reduce-ram-on-a-vm).
- The new total RAM must not be more than the **Max RAM per machine** setting for the cluster. See [Cluster Settings](../system/cluster-settings.md).
- The system must have sufficient available RAM for the added DIMMs.
- A VM can use either RAM hot-plug or memory ballooning. It cannot use both at the same time. For a comparison of the two options, see [Hot-Plug RAM vs. Memory Ballooning](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/hotplug-ram-vs-ballooning).
- The guest OS must support memory hot-add. See [Guest OS requirements](#guest-os-requirements).

### What happens after a migration, power cycle, or clone

- The hot-plugged RAM stays with the VM after a live migration and after a power cycle.
- When you clone a VM, the clone gets the same **RAM Adjustment** setting as the source VM.

## Guest OS requirements

The guest OS must support memory hot-add. Most current server operating systems support it. You do not need to enable a setting in the guest OS to receive hot-added memory. But on some Linux distributions, you must bring the new memory online before the guest can use it.

- **Linux:** The kernel must support memory hot-plug. Standard distribution kernels support it. The kernel adds the new memory as memory blocks, and each block must be online before the guest can use it. Many distributions, such as RHEL and its derivatives, bring new blocks online automatically. Some distributions, minimal images, and older releases leave the blocks offline. To make sure that new memory comes online automatically, see [The guest OS does not show the new RAM](#the-guest-os-does-not-show-the-new-ram).
- **Windows:** No configuration in the guest OS is necessary. Memory hot-add is supported on Windows Server editions. Older Home editions do not reliably support hot-adding memory.

### Applications

Some applications set their memory use only when they start. These applications do not use RAM that you add later until you change a setting or restart the application. For example:

- **Microsoft SQL Server:** Make sure that the **max server memory** setting allows SQL Server to use the added RAM.
- **Java applications:** The maximum heap size is set when the application starts. Restart the application with a larger heap size.

Refer to the application's documentation for its behavior with hot-added memory.

Test RAM hot-plug with your guest OS and applications before you use it on a production VM.

## Allow RAM hot-plug on a VM

Do this procedure one time for each VM. You must power off the VM first.

1. Power off the VM.
2. From the VM dashboard, click **Edit** on the left menu.
3. Go to the **Advanced** section of the VM settings.
4. Set **RAM Adjustment** to ***Hotplug DIMMs***.
5. Make sure that the **RAM** value is correct. This value sets the DIMM size for hot-plug. <!-- VERIFY: does the DIMM size reset to the current RAM total after a later power cycle? -->
6. Click **Submit**.
7. Power on the VM.

## Add RAM to a running VM

1. From the VM dashboard, click **Edit** on the left menu.
2. Increase the value in the **RAM** field. The value must be a full multiple of the DIMM size, for example 16 GB or 24 GB for a VM that started with 8 GB.
3. Click **Submit**. VergeOS adds the DIMMs to the VM, and the VM dashboard shows the new RAM total. VergeOS also records the change in the VM's logs.
4. In the guest OS, make sure that the new RAM shows. For example:
    - **Linux:** `free -h` or `lsmem`
    - **Windows:** Task Manager > **Performance** > **Memory**

## Reduce RAM on a VM

You cannot remove RAM from a running VM. To reduce RAM, you must power cycle the VM.

1. Power off the VM.
2. From the VM dashboard, click **Edit** on the left menu.
3. Decrease the value in the **RAM** field.
4. Click **Submit**.
5. Power on the VM.

## Adjust RAM with the API

Use the `AdjustRAM` action to add RAM to a running VM through the API.

<!-- VERIFY: endpoint, action string casing, and parameter names/units -->

```bash
curl -X POST "https://your-vergeos.example.com/api/v4/vm_actions" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "vm": "42",
    "action": "AdjustRAM",
    "params": {
      "ram": 16384
    }
  }'
```

The same limits apply as in the UI. The VM must have **RAM Adjustment** set to ***Hotplug DIMMs***, and the new RAM total must be a full multiple of the DIMM size. <!-- VERIFY: does the API also reject values that are not full multiples? -->

## Adjust RAM with a task

You can use the Task Engine to add RAM to a VM automatically. For example, you can add RAM on a schedule before a monthly reporting job.

When you create the task, select:

- **Object Type:** ***Virtual Machine***
- **Object:** Select the VM that you want to add RAM to.
- **Action:** ***Adjust RAM***

<!-- VERIFY: settings shown for the Adjust RAM action (new total vs. amount to add, units) -->

For the full procedure, see [Creating Automated Tasks](https://app.gitbook.com/s/sppYQkyIET58BuAo0kqm/automation/create-tasks).

## Troubleshooting

### The change is rejected because it is more than the maximum RAM per VM

`RAM exceeds max (<max RAM MB) allowed in '<cluster name>' cluster`

**Cause:** The new RAM total is more than the cluster's **Max RAM per machine** setting. The error message shows the maximum value.

**Fix:**

- Add fewer DIMMs.
- If the workload needs more RAM, an administrator can increase **Max RAM per machine** in the cluster settings. See [Cluster Settings](../system/cluster-settings.md) before you change this value.

### The change fails because there is not sufficient available RAM

"Unable to hotplug RAM: Not Enough RAM available on the host to support the increase without exceeding overcommit"

**Cause:** The system does not have sufficient available physical RAM for the added DIMMs.

**Fix:**

- Free RAM on the system. For example, power off or reduce RAM on VMs that you do not need.
- Add RAM or nodes to the cluster.

### The RAM field does not accept the amount that I want

`RAM must be increased in <DIMM size> MB increments on this VM (e.g. <valid RAM total> MB)`

**Cause:** The value is not a full multiple of the DIMM size. On a running VM, the **RAM** value must be a full multiple of the DIMM size (the VM's initial RAM). VergeOS does not round the value up.

**Fix:**

- Enter a full multiple of the DIMM size.
- To set a different amount, power off the VM, set **RAM** to the value that you want, and power on the VM.


### The guest OS does not show the new RAM

The change is accepted in the VergeOS UI, but the increase does not appear in the running guest OS.

**Cause:** One of these:

- The guest OS did not bring the new memory online. This is the most common cause on Linux.
- The guest OS does not support memory hot-add.
- The guest OS did not have sufficient free memory to add the new memory. The kernel uses some memory to manage each block that it adds. This can occur when a VM with very little initial RAM gets a large increase.

**Fix for Linux:**

Run these commands as root.

1. Look for offline memory blocks:

    ```bash
    lsmem
    ```

2. Bring all offline memory blocks online:

    ```bash
    for f in /sys/devices/system/memory/memory*/state; do
      grep -q offline "$f" && echo online > "$f"
    done
    ```

3. Make sure that the guest OS shows the new RAM:

    ```bash
    free -h
    ```

4. To bring memory online automatically the next time that you hot-plug RAM, create the file `/etc/udev/rules.d/40-memory-hotplug.rules` with this line:

    ```
    SUBSYSTEM=="memory", ACTION=="add", ATTR{state}=="offline", ATTR{state}="online"
    ```

    Another method is to add the kernel boot parameter `memhp_default_state=online`. A boot parameter takes effect after the next power cycle.

If the VM has very little free memory, add one DIMM at a time.

**Fix for Windows:**

- Make sure that the Windows edition supports memory hot-add. No other configuration in the guest OS is necessary.
- Make sure that the new RAM shows in Task Manager > **Performance** > **Memory**.

**If the guest OS shows the RAM but an application does not use it:** Change the application's memory settings or restart the application. See [Applications](#applications).

**If the guest OS does not support memory hot-add:** Power cycle the VM. The guest uses all of the RAM after it starts.

## Related pages

- [Hot-Plug RAM vs. Memory Ballooning](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/hotplug-ram-vs-ballooning)
- [VM and Tenant Hot-Plug Capabilities](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/tenants/vm-hotplug-capabilities)
- [Virtual Machine Fields](vm-field-descriptions.md)
- [Cluster Settings](../system/cluster-settings.md)
