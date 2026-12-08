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
  - "virtio balloon driver reclaim guest memory"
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

<!-- ROUGH DRAFT — not in SUMMARY.md yet. Items marked VERIFY need engineering confirmation. -->

# Hot-Plug RAM vs. Memory Ballooning

VergeOS 27.1 adds two ways to change the RAM of a running virtual machine (VM): **hot-plug DIMMs** and **memory ballooning**. This article tells how each option works, how they are different, and when to use each one.

{% hint style="info" %}
A VM can use only one of these options at a time. You select the option with the **RAM Adjustment** setting in the VM's advanced settings. You can change this setting only when the VM is powered off.
{% endhint %}

## Summary

| | Hot-plug DIMMs | Memory ballooning |
| --- | --- | --- |
| **RAM Adjustment value** | ***Hotplug DIMMs*** | ***Balloon*** <!-- VERIFY exact label --> |
| **Add RAM without a power cycle** | Yes | Yes, up to the RAM the VM had at power on <!-- VERIFY --> |
| **Remove RAM without a power cycle** | No | Yes <!-- VERIFY --> |
| **Size of each change** | Full DIMMs only. Each DIMM is the size of the VM's initial RAM. The UI accepts only full DIMM multiples. | Any amount <!-- VERIFY: minimum step/granularity --> |
| **Maximum RAM** | Cluster **Max RAM per machine** and available system RAM | RAM the VM had at power on <!-- VERIFY --> |
| **Guest OS requirement** | Guest OS must support memory hot-add | Balloon driver must be installed and running in the guest <!-- VERIFY: VirtIO-Win balloon driver/service for Windows; virtio_balloon for Linux --> |
| **What the guest sees** | Total memory increases | Total memory stays the same; the balloon driver holds the memory it gives back <!-- VERIFY: some Linux tools show reduced total --> |
| **Survives live migration and power cycle** | Yes | Yes |
| **Copied to clones** | Yes | Yes |
| **Available from API and Task Engine** | Yes (`AdjustRAM` action, ***Adjust RAM*** task) | <!-- VERIFY: same action? --> |

## How hot-plug DIMMs work

With hot-plug, VergeOS adds virtual memory modules (DIMMs) to the running VM. This is the same as installing more memory in a physical server that supports memory hot-add.

- Each DIMM is the same size as the VM's initial RAM. For example, a VM that starts with 8 GB can grow to 16 GB, 24 GB, 32 GB, and so on.
- On a running VM, the **RAM** field accepts only full multiples of the DIMM size.
- The new total must be within the cluster's **Max RAM per machine** setting and the RAM that is available on the system.
- You cannot remove DIMMs from a running VM. To reduce RAM, you must power cycle the VM.

For procedures, see [Hot-Plug RAM on a Running VM](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/hot-plug-ram).

## How memory ballooning works

With ballooning, a driver in the guest OS (the balloon driver) works with the hypervisor to give memory back or take it again while the VM runs.

- When you **decrease** the VM's RAM, the balloon "inflates." The driver takes memory from the guest OS and gives it back to the host. The guest cannot use this memory.
- When you **increase** the VM's RAM, the balloon "deflates." The driver gives the memory back to the guest OS.
- The VM cannot use more RAM than it had when it was powered on. The balloon can only return memory that the VM had at power on. <!-- VERIFY -->
- The guest OS must have a working balloon driver. Without the driver, the balloon cannot change the VM's memory. <!-- VERIFY: what does VergeOS show/do if the driver is missing? -->

<!-- VERIFY: How is ballooning driven in VergeOS? (a) admin sets a target RAM value, (b) host reclaims memory automatically under pressure, (c) free page reporting. The notes say "ballooned state survives migration and power cycles", which suggests an admin-set target. -->

<!-- VERIFY: How does VergeOS account for ballooned memory on the host? Is the released memory available to other workloads? Does N+1 / failover planning use the power-on RAM or the ballooned RAM? This is the most important question for customers. -->

## Key differences

### Direction of change

Hot-plug can only **add** RAM. Ballooning can **reduce** RAM and then return it.

If you need to give memory back to the system while a VM runs, use ballooning. If you only need to grow a VM, use hot-plug.

### Maximum size

Hot-plug can grow a VM past its power-on RAM, up to the cluster **Max RAM per machine** limit.

Ballooning cannot grow a VM past its power-on RAM. <!-- VERIFY --> To give a ballooned VM more RAM than it had at power on, you must power cycle it with a higher **RAM** value.

### Size of each change

Hot-plug changes RAM in full DIMMs. The DIMM size is the VM's initial RAM, so a small VM changes in small steps and a large VM changes in large steps. A 64 GB VM can only grow in 64 GB steps.

Ballooning can change RAM by any amount. <!-- VERIFY -->

### Guest OS requirements

Hot-plug needs a guest OS that supports memory hot-add. Most current server operating systems support it, but some desktop operating systems do not. <!-- VERIFY: Windows 10/11 -->

Ballooning needs a balloon driver in the guest. Linux kernels include the driver. On Windows, you must install the VirtIO balloon driver. <!-- VERIFY: included in the VergeOS guest tools / VirtIO-Win package? -->

### What the guest OS sees

After a hot-plug, the guest OS shows a larger total memory.

With ballooning, the guest OS usually shows the same total memory. The memory that the balloon holds shows as used. This can make memory monitoring inside the guest look different from the VergeOS dashboard. <!-- VERIFY with screenshots from Windows and Linux -->

### Performance

Hot-plug has no continuous overhead. After the DIMMs are added, the memory behaves like the memory the VM had at power on.

Ballooning has a small overhead while the balloon inflates or deflates. If you inflate the balloon too much, the guest OS can run out of memory. The guest can then swap to disk or stop applications. <!-- VERIFY: any VergeOS guardrail, such as a minimum floor? -->

## When to use each option

### Use hot-plug DIMMs when:

- A workload needs more RAM and you cannot schedule downtime. For example, a database server under unexpected load.
- You want the VM to keep the added RAM.
- The guest OS supports memory hot-add.
- You do not need to reduce RAM without a power cycle.
- The VM's initial RAM is a good step size. Small and medium VMs work best, because the DIMM size equals the initial RAM.

### Use memory ballooning when:

- You need to take RAM back from running VMs. For example, to free capacity before node maintenance.
- The VM's memory need goes up and down, and you want to return unused memory to the system.
- The guest OS has a working balloon driver.
- The VM does not need more RAM than it had at power on.

### Use neither option when:

- The VM has a fixed, known memory need.
- The workload is sensitive to memory latency and you want the most predictable performance.
- The guest OS supports neither memory hot-add nor a balloon driver.

Without either option, a VM keeps the RAM that it had at power on, and all RAM changes take effect at the next power cycle. <!-- VERIFY: label of the default RAM Adjustment value -->

## Change the RAM Adjustment option

1. Power off the VM.
2. From the VM dashboard, click **Edit** on the left menu.
3. In the advanced settings, set **RAM Adjustment** to the option that you want.
4. Click **Submit**.
5. Power on the VM.

{% hint style="warning" %}
You cannot change **RAM Adjustment** while the VM runs. Plan a maintenance window to change the option on production VMs.
{% endhint %}

## Related articles

- [Hot-Plug RAM on a Running VM](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/hot-plug-ram)
- [Understanding VergeOS VM Memory Management](guest-memory-management.md)
- [VM and Tenant Hot-Plug Capabilities](../tenants/vm-hotplug-capabilities.md)
- [Cluster Settings](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/system-administration/cluster-settings)
