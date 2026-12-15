---
title: Hot-Plug RAM vs. Memory Ballooning
slug: hotplug-ram-vs-ballooning
description: Compares the two RAM Adjustment options in VergeOS 27.1, hot-plug DIMMs and memory ballooning, and tells when to use each one.
author: VergeOS Documentation Team
date: 2026-12-04
semantic_keywords:
  - "hotplug DIMMs vs memory ballooning difference"
  - "RAM Adjustment option VM 27.1"
  - "change VM RAM without power cycle"
  - "Min RAM balloon driver reclaim guest memory"
  - "when to use memory hot-add or balloon"
use_cases:
  - choose_ram_adjustment_mode
  - compare_hotplug_and_ballooning
  - plan_live_vm_memory_changes
  - reclaim_memory_from_running_vms
tags:
  - virtual machines
  - memory
  - ram
  - hot-plug
  - ballooning
  - capacity planning
categories:
  - Virtual Machines
editor: markdown
dateCreated: 2026-12-04
---

<!-- DRAFT — items marked VERIFY need engineering confirmation. -->

# Hot-Plug RAM vs. Memory Ballooning

VergeOS 27.1 adds two ways to change the RAM of a running virtual machine (VM): **hot-plug DIMMs** and **memory ballooning**. This article tells how each option works, how they are different, and when to use each one.

{% hint style="info" %}
A VM can use only one of these options at a time. You select the option with the **RAM Adjustment** setting in the VM's advanced settings: ***Hotplug DIMMs***, ***Ballooning***, or ***None*** (the default). You can change this setting only when the VM is powered off.
{% endhint %}

## Summary

| | Hot-plug DIMMs | Memory ballooning |
| --- | --- | --- |
| **RAM Adjustment value** | ***Hotplug DIMMs*** | ***Ballooning*** |
| **Purpose** | Give a running VM more RAM | Reclaim RAM from a running VM, and give it back |
| **Field that you change** | **RAM** | **Min RAM** |
| **Add RAM without a power cycle** | Yes, past the VM's starting RAM | Yes, but only up to the VM's **RAM** value |
| **Remove RAM without a power cycle** | No | Yes, down to **Min RAM** |
| **Size of each change** | Full DIMMs only. Each DIMM is the size of the VM's initial RAM. | Any whole number |
| **Maximum RAM** | Cluster **Max RAM per machine** and available system RAM | The VM's **RAM** value |
| **Guest OS requirement** | Guest OS must support memory hot-add | Balloon driver must be installed and running in the guest |
| **If the guest OS is not ready** | The guest does not show the new RAM | VergeOS shows a **Guest Balloon Driver Not Detected** alarm |
| **Cluster RAM meter counts** | The VM's current RAM, including added DIMMs <!-- VERIFY --> | The VM's full **RAM** value, not the reclaimed amount |
| **After a live migration** | Added DIMMs stay | Current balloon level stays |
| **After a power cycle** | Added RAM stays | VM starts with full **RAM**, then reduces to **Min RAM** again |
| **Copied to clones** | Yes | Yes |
| **Special service VMs (such as NAS)** | <!-- VERIFY --> | Not allowed |
| **API and Task Engine** | `AdjustRAM` API action and ***Adjust RAM*** task | Change **Min RAM** through the UI or API <!-- VERIFY: task support --> |

## How hot-plug DIMMs work

With hot-plug, VergeOS adds virtual memory modules (DIMMs) to the running VM. This is the same as installing more memory in a physical server that supports memory hot-add.

- Each DIMM is the same size as the VM's initial RAM. For example, a VM that starts with 8 GB can grow to 16 GB, 24 GB, 32 GB, and so on.
- On a running VM, the **RAM** value must be a full multiple of the DIMM size.
- The new total must be within the cluster's **Max RAM per machine** setting and the RAM that is available on the system.
- You cannot remove DIMMs from a running VM. To reduce RAM, you must power cycle the VM.

For procedures, see [Hot-Plug RAM on a Running VM](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/hot-plug-ram).

## How memory ballooning works

With ballooning, a driver in the guest OS (the balloon driver) takes memory from the guest and releases it to the host. This creates memory pressure in the guest, so the guest gives up pages that are unused or less important. The host can use the reclaimed memory when host memory is scarce.

- The VM powers on with its full **RAM** value, the same as any VM. The balloon driver then reduces the guest's memory to the **Min RAM** value.
- **Min RAM** is equal to **RAM** until you change it, so a VM does not release memory until you lower **Min RAM**.
- When you lower **Min RAM**, the guest releases memory immediately. When you raise **Min RAM**, the guest gets memory back immediately, up to its **RAM** value.
- VergeOS tracks whether the balloon driver works. If the driver does not report, VergeOS shows a **Guest Balloon Driver Not Detected** alarm.

For procedures, see [Memory Ballooning](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/memory-ballooning).

## Key differences

### Direction of change

Hot-plug can only **add** RAM. Ballooning can **reduce** RAM and then return it.

If you need to take memory back from a running VM, use ballooning. If you need to grow a running VM, use hot-plug.

### Maximum size

Hot-plug can grow a VM past its starting RAM, up to the cluster **Max RAM per machine** limit.

Ballooning cannot grow a VM past its **RAM** value. It can only return memory that it reclaimed. To give a ballooned VM more RAM than its **RAM** value, power off the VM and increase **RAM**.

### Size of each change

Hot-plug changes RAM in full DIMMs. The DIMM size is the VM's initial RAM, so a small VM changes in small steps and a large VM changes in large steps. A 64 GB VM can only grow in 64 GB steps.

With ballooning, **Min RAM** can be any whole number up to the **RAM** value. <!-- VERIFY: unit -->

### Capacity planning

This difference is the most important one for capacity planning.

- **Hot-plug** adds real capacity to a VM. The cluster RAM meter counts the added DIMMs.
- **Ballooning** does not change the capacity that the cluster plans for. The cluster RAM meter, and VM placement, count the full **RAM** value of a ballooned VM, because the VM gets its full **RAM** at each power on. For example, a VM with 8 GB of **RAM** that is ballooned down to 2 GB still adds 8 GB to the cluster's used RAM.

Ballooning reduces the physical memory that a running VM uses on its host. It does not create free capacity to power on more VMs.

### Guest OS requirements

Hot-plug needs a guest OS that supports memory hot-add. Most current server operating systems support it. Some Linux distributions must bring the new memory online.

Ballooning needs a balloon driver in the guest. Linux kernels include the `virtio_balloon` driver. On Windows, you must install the VirtIO balloon driver from the VirtIO-Win drivers.

### What the guest OS sees

After a hot-plug, the guest OS shows a larger total memory.

With ballooning, the memory that the balloon driver holds is not available to the guest. Depending on the OS, the guest shows a lower total memory or shows the balloon memory as in use. <!-- VERIFY with screenshots from Windows and Linux --> VergeOS shows the RAM that the guest actually reports.

### Risk

Hot-plug has low risk. If the guest does not use the new RAM, the VM runs as before.

Ballooning has more risk. If **Min RAM** is lower than the memory that the guest OS and its applications need, the guest can become slow or crash. Always check the free memory in the guest before you lower **Min RAM**.

## When to use each option

### Use hot-plug DIMMs when:

- A workload needs more RAM and you cannot schedule downtime. For example, a database server under unexpected load.
- You want the VM to keep the added RAM.
- The guest OS supports memory hot-add.
- You do not need to reduce RAM without a power cycle.
- The VM's initial RAM is a good step size. Small and medium VMs work best, because the DIMM size equals the initial RAM.

### Use memory ballooning when:

- Host memory is scarce, and you want to take back unused memory from running VMs.
- A VM has more memory than it currently needs, and you want to release some of it without a power cycle, with the option to give it back later.
- The guest OS has a working balloon driver.
- The VM does not need more RAM than its **RAM** value.

Do not use ballooning to make room for more VMs. The cluster still counts the full **RAM** value of each ballooned VM.

### Use neither option when:

- The VM has a fixed, known memory need.
- The workload is sensitive to memory latency and you want the most predictable performance.
- The guest OS supports neither memory hot-add nor a balloon driver.
- The VM is a special service VM, such as the NAS service VM.

With ***None***, a VM keeps the RAM that it had at power on, and all RAM changes take effect at the next power cycle.

## Change the RAM Adjustment option

1. Power off the VM.
2. From the VM dashboard, click **Edit** on the left menu.
3. In the advanced settings, set **RAM Adjustment** to the option that you want.
4. Click **Submit**.
5. Power on the VM.

{% hint style="warning" %}
You cannot change **RAM Adjustment** while the VM runs. Plan a maintenance window to change the option on production VMs.

If you change **RAM Adjustment** away from ***Ballooning*** and later back, **Min RAM** is reset to equal **RAM**.
{% endhint %}

## Related articles

- [Hot-Plug RAM on a Running VM](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/hot-plug-ram)
- [Memory Ballooning](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/memory-ballooning)
- [Understanding VergeOS VM Memory Management](guest-memory-management.md)
- [VM and Tenant Hot-Plug Capabilities](../tenants/vm-hotplug-capabilities.md)
- [Cluster Settings](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/system-administration/cluster-settings)
