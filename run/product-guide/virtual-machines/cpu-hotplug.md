---
title: "CPU Hotplug"
description: "How to add CPU cores to a running VergeOS virtual machine without a restart, including the CPU Hotplug and Max Cores settings, guest OS requirements, verification steps, and troubleshooting."
semantic_keywords:
  - "add CPU cores to running VM without restart"
  - "VergeOS CPU hotplug max cores setting"
  - "hot-add vCPU online in guest Linux Windows"
  - "hot-added CPUs offline in guest alarm"
use_cases:
  - enable_cpu_hotplug_on_vm
  - hot_add_cores_to_running_vm
  - verify_hot_added_cpus_in_guest
  - online_hot_added_cpus_linux
  - plan_max_cores_for_vm
tags:
  - virtual-machines
  - cpu
  - hotplug
  - hot-add
  - cores
  - guest-agent
  - linux
  - windows
categories:
  - Virtual Machines
---

# CPU Hotplug

{% hint style="info" %}
**New in VergeOS 27.1**
{% endhint %}

CPU hotplug lets you add CPU cores to a running virtual machine (VM) without a restart. This is useful when a workload needs more processing power and you can't take it offline, such as a database server under unexpected load.

CPU hotplug only adds cores. To reduce a VM's cores, the VM must be powered off.

## How CPU Hotplug Works

CPU hotplug is turned on per VM, with two settings:

* **CPU Hotplug** turns the feature on for the VM.
* **Max Cores** sets the most cores the VM can have while it is running. This is the ceiling for hot-adding cores.

When CPU hotplug is on, the VM starts with its **Cores** value, and VergeOS keeps room to grow to **Max Cores**. To add cores to the running VM, you edit the VM and raise **Cores**. The new cores are plugged into the VM right away, and the VM log shows a line for each added core.

The guest OS then has to bring the new cores *online* before it can use them:

* **Windows** brings hot-added CPUs online on its own.
* **Linux with the QEMU guest agent** brings them online on its own: VergeOS asks the guest agent to online the new CPUs right after they are plugged in.
* **Linux without a guest agent** that can online CPUs may leave the new cores offline. VergeOS then raises an alarm with the command to bring them online. See [Hot-Added CPUs Offline In Guest Alarm](#hot-added-cpus-offline-in-guest-alarm).

## Requirements

* VergeOS 27.1 or later.
* **CPU Hotplug** must be turned on for the VM, and **Max Cores** must be higher than **Cores**. You can only change these settings while the VM is powered off.
* The guest OS must support CPU hot-add. See [Guest OS Support](#guest-os-support).
* For Linux guests, installing the [QEMU guest agent](vm-guest-agent.md) is recommended so that hot-added cores come online on their own.

## Enable CPU Hotplug on a VM

You can turn on CPU hotplug when you create a VM, or by editing an existing VM that is powered off.

1. Power off the VM, if it is running.
2. From the VM dashboard, click **Edit** on the left menu.
3. Expand the **Advanced** section.
4. Select the **CPU Hotplug** checkbox. The **Max Cores** field appears.
5. Enter a **Max Cores** value higher than the VM's **Cores** setting.
   {% hint style="warning" %}
   **Max Cores** defaults to the VM's **Cores** value. If you leave it the same as **Cores**, there is no room to add cores, and you can't hot-add any.
   {% endhint %}
6. Click **Submit**.
7. Power on the VM.

### Choosing a Max Cores Value

* **Max Cores** can't be higher than the cluster's **Max cores per machine** setting, as it is set when you edit the VM. See [Cluster Settings](../system/cluster-settings.md).
* **Max Cores** can't be changed while the VM is powered on. Choose a value with enough room for the growth you expect, so you don't need a restart later just to raise it.
* Keep **Max Cores** within the core count of a single node (and ideally a single CPU socket). A VM that grows past what one node can hold can't migrate during maintenance or a node failure.

### How Cores and Max Cores Work Together

* When **Max Cores** is the same as **Cores**, the two settings move together: raising **Cores** also raises **Max Cores** to match.
* When **Max Cores** is set higher than **Cores**, **Cores** can't go above **Max Cores**. To give the VM more cores than its current **Max Cores**, power off the VM and raise **Max Cores** first.

## Add Cores to a Running VM

1. From the VM dashboard, click **Edit** on the left menu.
2. Raise the **Cores** value. It can't be higher than the VM's **Max Cores**.
3. Click **Submit**.

The new cores are added right away with no restart. Check that the guest OS is using them, as described in [Verify Hot-Added Cores](#verify-hot-added-cores).

{% hint style="info" %}
**Lowering cores**

Hotplug can't remove cores. If you lower **Cores** while the VM is running, the change is refused with the message *Hotplug cannot remove cores; power cycle the VM to reduce its Cores*. To reduce cores, power off the VM, lower **Cores**, and power it on again.
{% endhint %}

## Adjust RAM with a task

You can use the Task Engine to add RAM to a VM automatically. For example, you can add RAM on a schedule before a monthly reporting job.

When you create the task, select:

- **Object Type:** ***Virtual Machine***
- **Object:** Select the VM that you want to add RAM to.
- **Action:** ***Adjust RAM***
- **Total RAM (MB)** The total RAM the VM should run with after adjustment.  


The task rounds the new RAM total down to a full DIMM, the same as the `AdjustRAM` API action. <!-- VERIFY: task uses the same rounding as the API action -->

For the full procedure, see [Creating Automated Tasks](https://app.gitbook.com/s/sppYQkyIET58BuAo0kqm/automation/create-tasks).

## Verify Hot-Added Cores

### On the VM Dashboard

The **CPU** row on the VM dashboard shows the VM's cores, CPU type, and **Max Cores** in parentheses, for example:

`2 cores, AMD EPYC Processor (6 max)`

When the guest reports fewer cores online than the VM is running with, the row also shows how many are online in the guest, for example *(4 online in guest)*. This count clears from the row once every core is online.

You can also add the **CPU Hotplug** and **Max Cores** columns to the **Virtual Machines** list to see which VMs have CPU hotplug turned on.

### In a Windows Guest

Use any of these methods:

* Open **Task Manager**, select the **Performance** tab, and click **CPU**. Check the **Logical processors** count.
* In PowerShell, run:

  ```powershell
  (Get-CimInstance Win32_ComputerSystem).NumberOfLogicalProcessors
  ```

### In a Linux Guest

Use any of these commands:

* Show the number of CPUs available to processes:

  ```bash
  nproc
  ```

* Show which CPUs are online and offline:

  ```bash
  lscpu | grep -i "line"
  ```

* Show the online CPU range directly:

  ```bash
  cat /sys/devices/system/cpu/online
  ```

If the guest agent is onlining the new CPUs, the VM log shows a line such as *Asking the guest agent to online CPUs N-M*, and `nproc` shows the new count shortly after.

## Hot-Added CPUs Offline In Guest Alarm

If a Linux guest leaves hot-added cores offline, VergeOS raises a **Hot-Added CPUs Offline In Guest** alarm. This happens when:

* The VM has no guest agent, or the guest agent can't online CPUs.
* The guest agent doesn't report the CPUs' state in time.
* A hot-added CPU is taken offline inside the guest later. The alarm appears within about a minute and names how many CPUs are offline.

The alarm includes the exact command to run inside the guest to bring the CPUs online. The command takes this form, where `N` is the CPU number:

```bash
echo 1 > /sys/devices/system/cpu/cpuN/online
```

The alarm clears on its own, within about a minute, once all the CPUs are online, or when the VM is powered off. Resolving the alarm acknowledges it.

To bring hot-added CPUs online on their own in future, install and enable the [QEMU guest agent](vm-guest-agent.md) in the guest.

## Behavior With Other VM Operations

| Operation | What happens |
| --- | --- |
| **Live migration** | Hot-added cores are kept. The destination node rebuilds the same set of CPUs. |
| **Power cycle** | The VM boots with its configured **Cores** value. Cores added through **Edit** are saved to that value, so they are kept. |
| **Guest reset** | The VM returns to its configured **Cores**. Cores added through **Edit** are kept; cores hot-added only through the API **Hotplug CPU** action are not. |
| **Clone** | The clone keeps the source VM's **CPU Hotplug** and **Max Cores** settings. |
| **Lowering Cores** | Refused while the VM is running; requires a power cycle. |

## Guest OS Support

CPU hot-add needs support in the guest OS. Before relying on it for a production workload, test it on a non-production VM that runs the same OS and version.

**Windows**

* Windows Server 2012 and later support CPU hot-add, and bring the new CPUs online on their own.
* Windows Server 2008 R2 supports CPU hot-add only in Datacenter edition.
* Windows client versions (Windows 10 and 11) have limited CPU hot-add support. Test before relying on it.

**Linux**

* Current Linux distributions support CPU hot-add through the kernel. Whether new CPUs come online on their own depends on the distribution's settings.
* Install the QEMU guest agent so VergeOS can bring hot-added CPUs online for you. Without it, you may need to online them by hand, as described in [Hot-Added CPUs Offline In Guest Alarm](#hot-added-cpus-offline-in-guest-alarm).

## Best Practices

* **Plan Max Cores ahead.** Because **Max Cores** can only be changed while the VM is off, set it when you build the VM, with room for the growth you expect.
* **Check the applications, not just the OS.** Some applications size their thread pools, worker counts, or licensing when they start, and won't use new cores until the application is restarted or reconfigured. Check the application's documentation.
* **Consider licensing.** Software licensed per core may need a license change when the VM gains cores.
* **Plan a restart when convenient for large changes.** Hot-adding cores avoids downtime now. Restarting the guest at the next maintenance window confirms the VM boots cleanly with its new core count.
* **Stay within migration limits.** A VM's cores and **Max Cores** must fit on another node for the VM to migrate during maintenance or a node failure.

## Troubleshooting

* **The Max Cores field doesn't appear.** Expand **Advanced** and select the **CPU Hotplug** checkbox. **Max Cores** only shows when **CPU Hotplug** is selected.
* **Can't change CPU Hotplug or Max Cores.** These settings can only be changed while the VM is powered off.
* **Can't set Max Cores as high as you want.** **Max Cores** can't be higher than the cluster's **Max cores per machine** setting.
* **Can't raise Cores while the VM is running.** **Cores** can't go above **Max Cores**. Power off the VM and raise **Max Cores** first.
* **Can't lower Cores while the VM is running.** Hotplug can only add cores. Power cycle the VM to reduce them.
* **The VM dashboard shows "(N online in guest)", or the Hot-Added CPUs Offline In Guest alarm appears.** The guest hasn't brought all the new cores online. Run the command shown in the alarm inside the guest, or install the QEMU guest agent.
* **The core count went back down after a power cycle or reset.** The VM returns to its configured **Cores**. Cores hot-added only through the API **Hotplug CPU** action aren't saved to that value. Edit the VM to set the **Cores** value you want to keep.

## Related Pages

* [Virtual Machine Fields](vm-field-descriptions.md)
* [VM Guest Agent](vm-guest-agent.md)
* [Live Migrations](live-migrations.md)
* [Cluster Settings](../system/cluster-settings.md)
* [Alarms](../operations/alarms.md)
