---
title: Virtual Machine Fields
semantic_keywords:
  - VM configuration fields reference VergeOS
  - virtual machine settings RAM cores CPU type
  - boot order machine type UEFI BIOS options
  - console type VNC Spice serial port settings
  - HA group cluster failover power loss options
use_cases:
  - configure_vm_settings
  - reference_vm_field_options
  - set_vm_boot_order_machine_type
  - configure_console_type_security
  - assign_ha_group_cluster
categories:
  - Virtual Machines
description: >-
  Complete reference for all VergeOS virtual machine configuration fields
  including name, RAM, CPU, boot order, machine type, console type, UEFI, and
  power settings.
tags:
  - virtual-machines
  - configuration
  - reference
  - fields
  - cpu
  - ram
  - boot-order
  - uefi
  - console
  - ha-group
---

# Virtual Machine Fields

**Name (required)** Searchable field. Displayable characters only; double quotations not allowed; spaces not allowed as first or last character. VM Name field is changeable after creation.

**Enabled \[checkbox]** Default is selected(enabled). When a VM is disabled, it cannot be powered on.

**Description (optional)** Multi-line field, allows for storing additional information about the VM. Description can prove very helpful in systems with large numbers of virtual machines and/or high virtual machine turnover.

**OS Family \[dropdown]** Select the OS type that will be installed/run on this virtual machine. Virtualization Flags are used to optimize based on the guest OS type. Performance can be adversely affected if an incorrect OS Family is selected.

* _FreeBSD_
* _Linux_
* _Windows_
* _Other_

**OS Description (optional)** Provides further documentation area for the VM; intended for additional information about the guest OS (ex: "RC1", "SP2", "Dev Edition", "Enterprise" etc.)

**Snapshot Profile \[dropdown]** Defines the snapshot schedule for the individual VM. Typically, this field is left blank because VM restores can easily be extracted from system snapshots. However, defining a snapshot profile here provides a way to perform additional, more frequent snapshots, and/or longer snapshot retention, and/or quiesced snapshots of the VM. The selection list includes all [Snapshot Profiles](https://app.gitbook.com/s/sppYQkyIET58BuAo0kqm/backup-and-dr/snapshot-profiles) available in the system.

**HA Group** (optional) HA Group value is used to define node affinity:

* **Affinity Group** - (value starts with a "+", e.g. "+webapp1") The system attempts to run VMS with the same +HA Group on the same node, allowing you to keep related workloads together for optimized performance.
* **Anti-Affinity Group** The system attempts to run VMs with the same HA group value across separate nodes. This is typically used to provide high availability of an application or service. (value must not start with a "+".)

**Cluster \[dropdown]** Defines the primary-choice cluster (at the time of VM Power On) to be used for the VM compute resources. Options include all clusters to which the user has permissions

**Failover cluster (optional) \[dropdown]** Defines secondary-choice cluster to be used when the primary cluster is unavailable (at the time of VM Power On). Options include all clusters to which the user has permissions.

**Preferred node (optional) \[dropdown]** Select the host node on which the VM will first try to start up. Options include all nodes within the selected cluster.

**Cloud-init Datasource \[dropdown]** Cloud-init Integration option

* _None_ - No Cloud-init functionality
* _Config Drive V2_ (Standard Cloud-init)
* _NoCloud_ (Standard Cloud-init, intended for configuration without a network connection)

**Owner User (optional) \[dropdown]** Allows for assigning a user to the given VM. Assigning _Owner User_ will automatically assign List/Read permissions for the VM to the given user and will auto-delete the VM if the assigned user account is deleted.

**RAM** The amount of RAM to allocate to the VM. (with GB or MB unit selection) The UI will allow assigning a VM a higher amount of memory than is actually available. However, if the defined amount of RAM is not available when a Power on command is issued, an error will be thrown and the VM will not start.

**Cores** The number of CPU cores to allocate to the VM. Cores can be over-provisioned; however, VM can only use actual cores available.

**CPU Type \[dropdown]** Typically it is recommended to keep the default setting as this will automatically select the CPU type that is optimized for the underlying physical host hardware (at VM creation). A different CPU type can be selected to accommodate legacy operating systems/applications and for allowing porting systems to failover sites where different physical host hardware is employed.

**Boot Order \[dropdown]** Defines the order in which disk devices are checked for a bootable operating system.

* _Disk_
* _Disk, CD-ROM (default)_
* _Disk, CD-ROM, Network_
* _CD-ROM_
* _CD-ROM, Disk_
* _Network_
* _Network, Disk_
* _Disk Order ID_

**Machine Type \[dropdown]** Emulated board architecture.

* _Q35_ - AHCI (recommended)
* _PC_ - IDE

**Console Type \[dropdown]**

* _VNC_ - provides basic graphical console connectivity; no audio or virtual USB support; adequate for most administrative uses
* _Spice_ - audio pass-through support; USB pass-through support (Note: audio and USB support require Spice client software.)
* _Serial Console_ - when selected, no graphics card is added and all VM output is directed to the serial port. A terminal emulator (xterm.js) can be used to connect to the serial port.
* _None_ - no console access is provided through the VergeOS user interface.

**Console Password Enabled (deselected by default)** If enabled, login is required with specified username/password for accessing the remote console option. Prompts for username and password fields displayed when the _Console Password Enabled_ field is checked.

**USB Tablet (selected by default)** When selected, a tablet pointer is emulated rather than a mouse, providing for less overhead and network traffic. For a command-line only VM, with no mouse, this option is unnecessary. For spice VMs that will use the client agent, this option is unnecessary.

**Video Card \[dropdown]**

* _Standard VESA 2.0_ (default) - recommended for most modern OS installations (except where high-performance video hardware is utilized).
* _Cirrus logic_ - very compatible with many installations. It is useful for older OS versions.
* _QXL_ - required when using Spice remote console protocol
* _VMWare SVGA-II compatible_ - this driver may be necessary for imported VMware VMs.
* _VirtIO_ - provides VGA passthrough. This is the best option to leverage better video adapter hardware (e.g. hardware accelerated) on physical nodes; typically the best choice for VDI solutions, where high-performance physical video adapters are used. This option is not recommended when physical nodes employ low-performance, basic video adapter hardware.

**RTC Base** Sets the time clock for the VM

* _UTC_ - Universal Time Clock
* _Local Time_ - local time, based on the timezone of the VergeOS system

{% hint style="success" %}
- Linux typically expects time in UTC format
- Windows typically expects time in local time; hence, this setting should be set to Local Time -OR- appropriate registry change can be made within Windows to use UTC. The following KB article provides additional information: [Windows Time Shift](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/windows-time-shift).
{% endhint %}

**UEFI (deselected by default)** Selection needed will typically depend on the guest OS to be used on the VM. (selected=UEFI, unselected=BIOS) Modifying this option on an existing VM requires a power cycle of the VM.

**Serial Port \[checkbox]** When enabled, a virtual serial port is created; used only for guest OS compatibility (ex: Ubuntu Cloud images require a serial port for installation.) Note: When Serial Console is selected for the _Console Type_, this option is not displayed and a serial port is automatically created and assigned to the console.

**Boot Delay (optional)** (in Seconds) Used to control the timing of booting the VM when the owning tenant/cloud is powered on. For example, a delay can be specified on a web server to allow time for its database server to boot and load first, before the web server VM is powered on.

**On Power Loss \[dropdown]** Determines the action taken when power is restored to the VM. (This can be after a physical power loss or after the owning tenant is powered off/on in the VergeOS UI.)

* _Last State_ - VM will only be powered on if it was on at the time of power loss.
* _Leave Off_ - VM will not be powered on when power is restored (regardless of its state at time of power loss)
* _Power On_ - VM will be powered on when power is restored (regardless of its state at the time of power loss)

**Disable Power Cycle \[checkbox]** By default, when a reboot is initiated from the guest OS, the system will perform a complete power cycle (which re-initiates all the VM hardware.) When this option is selected, a guest-OS-initiated reboot will simply reset the guest operating system without a power cycle/hardware reset.

## Advanced Fields

Click **Advanced** to show these fields.

**Advanced Properties** A list of property/value pairs that change VM parameters that are not available in the standard fields. Use the toolbar to add, edit, delete, and reorder properties. For the available properties, see [VM Advanced Options](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/vm-advanced-options).

{% hint style="warning" %}
Incorrect advanced properties can prevent the VM from starting. Change them only if you understand their effect.
{% endhint %}

**Machine migration power-cycle timeout** (in seconds) The maximum time that the system waits for this VM to respond during a migration before it power cycles the VM. A value of _0_ (default) uses the system-wide **Machine migration power-cycle timeout** setting. See [Advanced System Settings](../system/advanced-system-settings.md).

**Allow Hotplug (selected by default)** Allows drives and NICs to be added or removed while the VM is running. Disable if the guest OS or emulated hardware does not support it. Change this setting only when the VM is powered off. See [VM and Tenant Hot-Plug Capabilities](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/tenants/vm-hotplug-capabilities).

**CPU Hotplug (deselected by default)** Allows CPU cores to be added while the VM is running. The guest OS must support CPU hot-add. Change this setting only when the VM is powered off. When enabled, the **Max Cores** field is shown.

**Max Cores** Shown when **CPU Hotplug** is selected. The maximum number of cores that can be added to the running VM. Defaults to the **Cores** value. To hot-add cores, the VM must be running; enter the new total as a whole number of cores, up to **Max Cores**.

**RAM Adjustment \[dropdown]** Selects how RAM can be changed while the VM is running. A VM can use only one option. Change this setting only when the VM is powered off.

* ***None*** (default) - RAM changes can only be made while the VM is powered off; changes take effect at the next power on
* ***Hotplug DIMMs*** - RAM can be added to the running VM in full DIMMs. Each DIMM is the size of the VM's initial RAM. RAM cannot be removed without a power cycle. See [Hot-Plug RAM on a Running VM](hot-plug-ram.md).
* ***Ballooning*** - The VM is provisioned with the full configured RAM. A balloon driver in the guest OS then reduces the RAM in use down to the **Min RAM** value, and the host reclaims the difference. Raise **Min RAM** to give memory back to the guest. The guest OS must have a balloon driver. Hotplug DIMMs are not used when Ballooning is selected. Ballooning is not available for VergeOS service VMs. See [Memory Ballooning](memory-ballooning.md).

**Min RAM** Shown when **RAM Adjustment** is ***Ballooning***. The amount of RAM that the balloon driver reduces the running guest to. Must be a whole number, at least 256 MB, and cannot be more than **RAM**. Defaults to the **RAM** value. The UI shows that the guest balloon driver is not detected until the guest reports one. Changes take effect on the running VM immediately. See [Memory Ballooning](memory-ballooning.md).

For a comparison of the options, see [Hot-Plug RAM vs. Memory Ballooning](https://app.gitbook.com/s/QZBMFpokMv2vWTIRbFzA/virtual-machines/hotplug-ram-vs-ballooning).

**Nested Virtualization (deselected by default)** Exposes the host CPU's hardware virtualization extensions to the VM, so that the VM can run its own hypervisor (for example, Hyper-V in a Windows guest). Nested virtualization must also be enabled for the cluster. See [Cluster Settings](../system/cluster-settings.md).

**IOMMU (deselected by default)** Adds a virtual IOMMU device to the VM. Some guest features require an IOMMU, such as device assignment inside the guest (for example, VFIO in a Linux guest) and DMA protection features in Windows. The system adds an Intel or AMD IOMMU based on the VM's **CPU Type**. The CPU type's vendor must match the CPU vendor of the node that runs the VM, or the VM does not start.

**Disable Hypervisor Flag (deselected by default)** Hides the hypervisor flag from the guest OS, so that the guest does not detect that it runs in a VM. Use this only for software that refuses to run in a VM. The guest OS can lose virtualization-specific optimizations when this option is enabled.

**Use a legacy USB controller for older operating systems (deselected by default)** Emulates an EHCI (USB 2.0) controller instead of the default xHCI (USB 3.x) controller. Enable this for older guest operating systems that do not include xHCI drivers.

**BIOS Serial Number (optional)** The SMBIOS system serial number that the VM reports to the guest OS. Leave blank to use a unique serial number derived from the system ID. Click the refresh icon to generate a random serial number. Set a specific value when software licensing or asset-management tools depend on a known serial number, for example after you migrate a VM from another platform.

{% hint style="info" %}
Changes to **Nested Virtualization**, **IOMMU**, **Disable Hypervisor Flag**, the legacy USB controller, and **BIOS Serial Number** take effect at the next power on of the VM.
{% endhint %}
