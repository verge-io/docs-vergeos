---
title: "26.2"
description: "Release notes for VergeOS 26.2: shared multi-writer disks, updated kernel and OS packages, graphical boot, advanced BGP configuration, PTP support, native vSAN alarms, and restored full chassis node replacement."
semantic_keywords:
  - "VergeOS 26.2 release notes new features"
  - "VergeOS shared disks multi-writer clustering"
  - "VergeOS kernel update 6.18"
  - "VergeOS BGP configuration vtysh"
  - "VergeOS Precision Time Protocol PTP"
  - "VergeOS vSAN alarms monitoring"
  - "VergeOS node replacement chassis swap"
use_cases:
  - review_26_2_new_features
  - plan_upgrade_to_26_2
  - configure_shared_disks
  - enable_ptp
  - configure_advanced_bgp
  - monitor_vsan_alarms
  - perform_node_replacement
tags:
  - release-notes
  - vergeos-26
  - shared-disks
  - kernel-update
  - bgp
  - ptp
  - vsan
  - monitoring
  - installer
  - node-replacement
categories:
  - Release Notes
---

# 26.2

{% hint style="info" %}
**Release Information**

- **Release Date**: October 2026  
- **Previous Version**: 26.1.8 (August 2026)  
- **Upgrade Floor**: 26.1.6 or later  
- **End-of-Life**: TBD
{% endhint %}

{% hint style="warning" %}
**Node Reboot Order When Upgrading from 26.1**

When you upgrade from 26.1 to any 26.2 release, the order in which nodes reboot depends on the 26.1 version you upgrade from:

- **From 26.1.6:** node1 reboots last. This prevents large or busy systems from running a transaction validation when they reconnect to node1 after the update.
- **From 26.1.7 or a later 26.1 release:** node2 reboots first.

If you reboot nodes manually instead of selecting **Reboot** in **System > Updates**, follow the same order. Reboot one node at a time, put each node into [Maintenance Mode](https://docs.verge.io/run-the-platform/operations/maintenance-mode) before you reboot it, and wait for it to return to service. Before you continue to the next node, wait until the vSAN shows all tiers as online and healthy (green).
{% endhint %}

## Major Features & Themes

### Summary

VergeOS 26.2 is a major feature release. The headline capability is **shared (multi-writer) disks**, which let a single disk be attached to multiple VMs at once and unlock guest-clustered workloads such as Windows Failover Clustering and Cluster Shared Volumes. The release also rebases the platform on an updated kernel and core OS packages, reworks VergeFabric for scale and adds advanced BGP configuration and VLAN load-balancing bond modes, brings full Precision Time Protocol (PTP) support, and significantly expands visibility with a native vSAN alarm framework and per-core CPU statistics. Alongside these, 26.2 includes a large set of stability, security, and usability fixes carried in on the 26.2.x patches.

### Shared Disks for Clustered Workloads

{% hint style="success" %}
**Multi-Writer Disk Support**

- Attach one disk to multiple VMs concurrently for guest-level clustered filesystems and shared-disk HA (Microsoft CSV, Windows Failover Clustering)
- Shared disks present proper NAA/WWN identity and support SCSI-3 Persistent Reservations
{% endhint %}

### Single-Node Deployments

{% hint style="success" %}
**No Core Fabric Network Required**

- A single-node system has no node-to-node vSAN or fabric traffic, so no Core Fabric Network is required
- See [Single-node systems](https://docs.verge.io/plan-and-deploy/implementation-guide/sizing#single-node-systems) for node requirements
{% endhint %}

### Advanced BGP Configuration

{% hint style="success" %}
**Direct BGP Console Access**

- Configure BGP directly from a secured console shell inside the virtual network, with configuration persisted across restarts
{% endhint %}

### Precision Time Protocol (PTP)

{% hint style="success" %}
**Host and Guest Time Synchronization**

- Enable PTP on the host and pass kvmclock through to guests
- Per-node time-sync status on the time dashboard
{% endhint %}

## 26.2.4 (December 2026)

### Summary

VergeOS 26.2.4 is a maintenance release with fixes for system snapshots, VM timekeeping and recovery, remote logging, and a set of dashboard and list-page corrections. It also adds support for recent NVIDIA vGPU driver releases.

{% hint style="warning" %}
**Upgrade Paths to 26.2.4**

Systems on 26.1.6 or later, or on any 26.2 release, can upgrade directly to 26.2.4. Systems on 26.0, or on 26.1 earlier than 26.1.6, must first update to [26.1.8.1](26-1-release-notes.md#id-26.1.8.1-october-2026).
{% endhint %}

### System Snapshots

- **Restoring a VM snapshot taken in a system snapshot now restores the correct VM.** Snapshots could previously be matched to the wrong VM, restoring one VM with another VM's disks and settings.
- **Recovering a VM from a system snapshot now keeps the VM's cluster assignment.** The cluster recorded in the snapshot is used when it still exists on the current system. When it can't be matched, for example on a snapshot restored to a different system, the VM recovers on a suitable cluster instead of coming back cluster-less or in the wrong place.
- Deleting snapshots without permission now shows a clear permissions error. The previous "missing file or directory" message led several customers to open support cases.
- System snapshots taken before an update are now kept for one day by default on newly deployed systems, leaving more room to roll back after a problematic update. Existing systems keep their current setting.

### Virtualization

- **Editing a VM no longer resets its clock settings.** Previously, saving a VM's settings for any reason silently switched the hardware clock (**RTC Base**) back to the default for the guest's operating system type, throwing Windows and domain-joined guest clocks off at the next power cycle.
- **Powering off a VM no longer interrupts another VM's networking.** After a NIC was removed from a running VM, its interface name could be reassigned to a different VM on the same node. Powering the first VM off then deleted the interface the second VM was using.
- Windows guests no longer log false clock-change alarms. Guests that write their own clock could trigger "VM clock has changed" messages even though the clock was correct the whole time. When a real offset is logged it now states ahead or behind rather than a raw signed number, and the log notes when the clock comes back in sync.
- Cloned VMs now inherit **Allow Export** and **Migration Method** from the source VM instead of resetting to defaults.

### Platform & Drivers

- Added support for NVIDIA vGPU drivers 21.0, 20.4, 20.3, 20.2, 19.8, 19.7 and 19.6, and GRID 21.1, and fixed an installation issue with the vGPU 19.7 driver.
- TSO is now disabled on Broadcom `bnx2x` adapters in addition to GRO and LRO, addressing throughput problems with these cards.
- Files in `/tmp` are no longer removed on running systems.

### Networking

- Remote syslog forwarding over TCP now reconnects on its own after a node reboot or failover, instead of staying down until the setting was re-saved.

### Backup & DR (oVirt)

- Fixed search, filtering, sorting, and paging on the oVirt list pages, including checkpoints, backups, and image transfers. Search fields on these pages previously had no effect.
- Pagination, search filters, and sorting are now honored on all oVirt collection endpoints, including the tags and datacenter storage domains collections.

### User Interface

- Fixed shift-click range selection on list pages selecting everything below the clicked row instead of stopping at it.
- Fixed the Cluster page inside a tenant no longer showing the tenant's nodes.
- Fixed the New Volume Sync form opened from the NAS menu showing empty source and destination volume dropdowns.
- Fixed a vSAN diagnostics integrity check run with Monitor Progress freezing the page behind a loading screen until the check finished.
- Fixed the NFS Clients query in NAS diagnostics always failing with a query error.

### Authentication & Access

- Applications using OpenID Connect can now receive a verified-email flag in their tokens, configured per system.

## 26.2.3 (November 2026)

### Summary

VergeOS 26.2.3 is a maintenance release with fixes for site sync, VM placement and migration, VMware and OVA import, and a set of vSAN, networking, and dashboard issues. It also updates the kernel and firmware baseline.

{% hint style="warning" %}
**Upgrade Paths to 26.2.3**

Systems on 26.1.6 or later, or on any 26.2 release, can upgrade directly to 26.2.3. Systems on 26.0, or on 26.1 earlier than 26.1.6, must first update to [26.1.8.1](26-1-release-notes.md#id-26.1.8.1-october-2026).
{% endhint %}

### Security

- The Linux kernel is updated to 6.18.63 and linux-firmware to the October 19, 2026 snapshot, which include the fix for [CVE-2026-99288](https://nvd.nist.gov/vuln/detail/CVE-2026-99288). No manual action is required.

### Storage (vSAN)

- **Fixed site sync setup leaving stray vSAN users behind when it fails part-way.** Setup now cleans up after itself, and leftover users from an earlier failed setup are removed automatically after upgrading.
- **Fixed Fibre Channel paths timing out under load.** The transport timeout is now adjustable.
- Fixed a disk being treated as uninitialized when it was re-presented on a different path.
- Fixed multipath failover sometimes preferring a worse path than the one already in use.
- Fixed spurious permission errors logged when the vSAN master is in legacy mode.
- Fixed controller elections being blocked by a local node.
- Fixed files left stranded on non-master nodes.
- ISO cloning now waits for storage to shut down cleanly before exiting.

### Virtualization

- **Fixed migrations over-committing RAM on a destination node when several VMs migrate at once**, such as during maintenance mode or a bulk migrate. This could leave a VM stuck retrying its migration.
- **Power-on failures now report the reason for tenant nodes and other non-VM machines**, stating which resource is short and what was requested versus available, as VM power-on already does.
- Fixed hot-plugging a drive that reuses the slot of a drive removed earlier, which could leave the drive stuck and undeletable until the VM was stopped.
- Power-on requests sent through `/v4/<type>/<key>/poweron` now honor `preferred_node` for VMs, networks, and containers.

### Import & Export

- **Fixed VMware Services that connect directly to an ESXi host (not vCenter) failing to collect VM inventory on 26.2.** Inventory collection resumes after the upgrade, with no reconfiguration needed.
- Fixed an error that prevented importing a VM from an OVA file on a volume.
- Fixed an error when a provider imports a Shared Object that a tenant created.

### Networking

- Fixed network fabric startup problems on systems with a large number of networks.
- Increased the default neighbor (ARP) table thresholds for larger environments.
- The tenant Layer2 Networks list now shows the interface network and VLAN.

### Platform & Drivers

- Disabled GRO and LRO on Broadcom `bnx2x` adapters, which caused reduced throughput in some configurations.

### Update & Installation

- **Selecting Reboot in System > Updates now requires a typed confirmation when any node is in maintenance mode**, and names the node or nodes involved.
- Fixed boot file generation when updating from an older version.

### System & Logging

- The login dashboard now shows the external IP addresses used for API/UI access.

### User Interface

- The Nodes dashboard now shows per-drive read/write rates and IOPS.
- Fixed the Networks dashboard rendering a blank page when no networks are running.
- List-view filters can now be pinned so they persist through your session.
- Tenant node lists now show per-node RAM usage.
- Fixed the VMware Service dashboard jumping and losing its scroll position each time the Service Stats graph refreshed. Zooming in on the graph also works correctly now.
- Removed the redundant "(MB)" from Max RAM on the Clusters page.

## 26.2.2.1 (October 2026)

### Summary

VergeOS 26.2.2.1 is a maintenance release focused on storage reliability, cluster availability, and security. It includes a kernel update that addresses a critical virtualization escape vulnerability, a set of vSAN fixes for shared-disk clustering and node maintenance, improved update behavior for large environments and PXE nodes, and a collection of UI, audit-log, and permissions corrections.

{% hint style="warning" %}
**Upgrade Paths to 26.2.2.1**

Systems on 26.1.6, 26.1.7, or 26.1.8 can upgrade directly to 26.2.2.1. Systems on 26.0, or on 26.1 earlier than 26.1.6, must first update to [26.1.8.1](26-1-release-notes.md#id-26.1.8.1-october-2026). Release 26.1.8.1 includes a hotfix that improves stability for systems with hundreds of networks.
{% endhint %}

### Security

- The Linux kernel in 26.2.2.1 is updated to 6.18.57, which includes the fix for [CVE-2026-99999](https://nvd.nist.gov/vuln/detail/CVE-2026-99999) (PwnEscape), a critical vulnerability that could let an untrusted guest VM escape to the host. Update affected systems as soon as practical.
- **Fixed an issue where a rejected user creation could still leave a working login.** A create request rejected with a validation error no longer leaves behind an enabled identity with a credential.
- **Fixed a permission check that did not use the user's physical-access setting.** Permission edits could fail for some users, and other users were not fully protected.

### Storage (vSAN)

- **Fixed an issue where snapshots being synced to a site could get stuck in repairs.**
- **Fixed VMs stopping with I/O errors while another node was in a maintenance reboot.**
- **Fixed an issue where a node could enter maintenance mode before its data was fully redundant.**
- **Shared disks now pass I/O errors through to the guest** instead of stopping the VM, allowing clustered guests to make their own failover decisions.
- Fixed boot partition updates that could stall when several nodes updated at the same time.
- Fixed Windows failover-cluster VMs losing recognition of newly attached shared disks after repeated cluster validations.
- Fixed SCSI-3 persistent reservation validation failures on shared virtio-scsi disks during Windows cluster validation.
- Fixed Fibre Channel device-path mismatches during some HBA failures, where LUNs could end up associated with the wrong device path.
- Increased the multipath read timeout when all nodes are online, so a path that recovers quickly is no longer abandoned prematurely.
- Fixed vSAN errors when removing a node from a cluster.
- Restored accurate CPU IO Wait reporting. Idle cores no longer display inflated IO Wait values, and the temporary workaround that suppressed these statistics is no longer needed.

### Update & Installation

- **Fixed upgrades on systems with hundreds of networks.** The network fabric now updates before the rest of the update starts.
- **A node interrupted by a hard reboot during an upgrade now repairs its kernel mismatch automatically on boot.**
- Fixed PXE nodes losing network visibility during the update process, which could cause errors on VMs.
- Optional packages are now correctly marked after an upgrade, so previously installed AI packages can be uninstalled.

### Networking

- Corrected the bonding options shown when creating or editing an external network, including the primary bond interface field and bridged-mode selection.

### Snapshots

- Fixed a snapshot error when a VM has two tags in the same category whose names differ only by letter case. The snapshot now completes without logging an error.

### System & Logging

- Cluster edits now write an audit entry to the System Log, including changes such as disabling CPU sleep states and KVM nesting.

### Alarms & Monitoring

- Fixed nodes showing 100% CPU usage caused by an ACPI power-management module.

### User Interface

- Fixed column dragging in the VM list view, which could remove columns or leave visual artifacts.
- Fixed menus stacking on top of each other when more than one ⋮ menu was opened.
- Improved WebUI and API upload throughput, which had regressed relative to 26.0 in some environments.


## 26.2.1 (October 2026)

### OS, Installer & Update Process

#### Operating System

- **VergeOS 26.2 is rebased on an updated kernel and core OS packages.** The underlying operating system was refreshed including a newer kernel (6.18.x), updated firmware and networking drivers, and a modern graphics stack. This brings newer hardware support and a more current set of system utilities.
- **The boot process is now graphical.** Nodes display a clean, branded boot screen instead of scrolling service logs, showing the system name and vSAN mounting progress. If a vSAN needs to be interrupted while mounting, or an encryption key must be entered because no USB key is present, the boot screen now prompts for it properly — the encryption key prompt on an encrypted node no longer overlays the boot status text.
- **CLI logins now display system health.** Logging in to a node via SSH, the local console, or the serial/remote console now shows a summary of system status at login.
- **Additional cleanup.** Node startup no longer restarts NTP/PTP services or re-flashes the boot partition when the time configuration is unchanged, the node reboot alarm message was cleaned up, and a startup open-inodes message was downgraded from an error to a warning.

#### Installer

- **Node replacement now supports a full chassis replacement (drives and all).** The installer's node-replace path has been rebuilt as a guided flow: choose **Node Replace**, pick the node to replace, then explicitly choose the drive disposition (new drives, keep existing drives, or PXE boot). The previous dead-end that blocked the "no, do not keep drives" answer is gone, and drives are matched to tiers with size validation so a chassis swap can be completed self-service.
- **The installer's Controller role label no longer implies a two-node limit.** The `(node1/node2)` wording was dropped, since any node can be added as a Controller — which is how an N+1 system is converted to N+2.
- **The installer now reports licensing limits when adding nodes.** Attempting to install more nodes than a license permits now produces a clear message identifying the license restriction, instead of a generic failure that looked like a configuration problem.
- **Single-node installations no longer require a core network.** A single node has no peer node, so no inter-node traffic path is needed.
- **Fixed PXE boot on UEFI nodes**, and fixed an issue where a PXE install could appear to fail when it had actually succeeded.

#### Update Process

- **Upgrades to 26.2 must come from 26.1.6 or later.** Systems on earlier releases must first update to a 26.1.6-or-newer build before they can upgrade; the update package enforces this.
- **Optional packages can now be installed with their dependencies and uninstalled cleanly.** Installing an optional package automatically pulls in everything it depends on, and uninstalling one cascades to dependents, so the system is never left in an inconsistent state. This also fixed a regression where a fresh install was incorrectly flagged as needing a reboot.
- **The Private AI service is now an optional download package** rather than being bundled in the ISO, following the same pattern as oVirt. This significantly reduces the base ISO size and download footprint for environments that do not use Private AI; the service can be downloaded and installed on demand.
- **Packages can run a pre-flight script when installed.** Before a package is installed, a script shipped with it can check for conditions such as use of deprecated features and indicate whether the install should proceed. A similar pre-flight check already runs before system updates.
- **Packages now use customer-facing names.** Package aliases were finished and surfaced in the UI: `yb` is now **vergeos-ui**, `ybos` is now **vergeos**, and `yb-help` is now **help**.
- **A hotfix was added so that node1 reboots after node2 during an update.**

### Storage (vSAN)

- **Shared disks are now supported for clustered workloads.** A disk can be marked as shared and attached to multiple VMs at once, allowing guest-level clustered filesystems and shared-disk HA stacks such as Microsoft Cluster Shared Volumes (CSV) and Windows Failover Clustering to run on VergeOS. Shared disks use a SCSI interface, and I/O is no longer serialized or exclusively locked when a disk is flagged shared — write coordination is left to the guest cluster.
- **Fixed a vSAN instability when deleting a node at the same time as a repair-count query.** Resolved a timing scenario in which removing a node at the exact moment the system queried repair counts could crash the instability.
- **Improved Fibre Channel path failover.** vSAN devices now fail over to a surviving, fully-available FC fabric path on a read error instead of remaining closed until the original path returns, and a background health monitor now tracks alternate paths.
- **SSD drives no longer raise alarms based on power-on hours.** SSD drives that do not properly report wear level will no longer raise an alarm based on high hours.  (Wear level percentage reported for these drives will still fall back to calculating based on power-on hours.)
- **Fixed SMART statistics getting stuck as unavailable.** A drive with a healthy SMART feed could permanently show no SMART stats after a transient controller failure, because a later write in the same scan reverted the recovery. The recovery path was corrected so the flag clears without requiring an appserver restart.
- **vSAN can now raise alarms.** The vSAN gained a native alarm capability with dedicated alarm types, exposed for use in the UI and logged to syslog.
- **Improved vSAN diagnostics.** vSAN diagnostics now use vcmd for inode lookups instead of the legacy find command, and more vSAN directories are included in diagnostic bundles.
- **Volumes with a stale file handle are now reported in the UI.** Added error handling and reporting around the stale file handle condition on export volumes, so a volume that needs to be reset is surfaced to the user instead of silently failing scheduled exports.
- **A system restore now halts when a vSAN tier is 95% or more full.** Instead of completing a restore into a tier that is critically short on space, the restore pauses and provides CLI access so space can be freed before it finishes.
- **Additional vSAN fixes.** Alarms for a vSAN stuck in repairing now resolve automatically, hotplugging a virtio disk no longer creates a duplicate drive entry, IDE and AHCI disks now receive the same read/write error policy that SCSI disks get, and a harmless root-key error no longer appears while installing a second node.

### Virtual Machines & Compute

- **VMs now report unique serial numbers instead of sharing the host serial.** Each VM is given its own deterministic SMBIOS serial number, so asset-management and inventory tools can distinguish VMs that previously all appeared as a single device.
- **Pass-through and vGPU devices now work beyond PCI domain 0000.** Systems with more than one PCI domain can pass through devices on every domain; devices in domain 0000 continue to display without the domain prefix, while other domains show the full address.
- **Removed unsupported NVIDIA vGPU driver versions.** Following the kernel update, only 16.14+, 19.4+, and 20.0+ drivers are supported — 17.x and 18.x no longer function. Updates to this release are blocked while an unsupported version is installed in a resource group.
- **Editing a vGPU resource group no longer overwrites its description.** The saved description is preserved instead of being replaced by the driver-file name.
- **Added the CPU types introduced with QEMU 11.** ClearwaterForest, Diamond Rapids, EPYC-Turin, and SierraForest are now selectable, and the CPU flag warning for emulated types was corrected.
- **VRAM size can now be configured per VM.** A new field on the video adapter settings allows more than the adapter default.
- **A custom OVMF firmware / EFI disk image can now be imported for a VM.** An opt-in, per-VM option allows a vendor-supplied UEFI firmware image to be used in place of the auto-generated EFI disk, enabling appliances that ship their own signed firmware — such as SonicWall NSv, which validates its Secure Boot certificates at boot. The managed EFI disk remains the default.
- **Fixed a migration stall when workloads sharing an HA group outnumbered nodes.** A VM belonging to an HA group could fail to finish migrating when the group had more members than the system had nodes.
- **VM clones now honor the preserve options when quiescing.** Cloning a running VM with a guest agent no longer reuses the source MAC address when the preserve option is not selected.
- **VM snapshot restores no longer drop or swap tags that differ only by letter case.** Tags were previously re-attached by a case-insensitive name match, so a restored VM could silently lose a tag or pick up the wrong case-variant tag. Tags are now restored exactly as they were attached.
- **A Preferred Node column is available in the VM list**, hidden by default.
- **The VM list can now show an IP Address column** populated from the Guest Agent, with sorting and filtering.
- **Power-on failures due to insufficient resources now list the reasons**, naming the nodes considered and why each was unable to host the VM.
- **Added a grace period for guest agent warnings.** A VM that is powering off no longer logs a guest agent warning during the normal shutdown window.

### Networking & Fabric

- **BGP advanced configuration.** Administrators configuring BGP can now drop into a vtysh shell within the virtual network and run BGP commands directly, providing a flexible path for the complex configurations that are hard to express through the UI. Shell access is secured to prevent breaking out, and manual configuration is saved to disk so it persists across restarts.
- **Fabric performance with hundreds of networks.** Reworked the fabric to keep up on systems running large numbers of networks (reproduced at 600). Previously, fabric change processing could take long enough to miss the heartbeat window, allowing the core to time out and fail over.
- **Fabric alarms no longer fire for nodes that are intentionally gone.** Deleting a node or shutting it down gracefully no longer generates fabric alarms across the remaining nodes. Previously the fabric monitor was not notified when a node departed, and every node raised alarms for a node that was no longer part of the system.
- **New alarm for stranded virtual wires.** When a virtual wire connecting two networks cannot be co-located because the two network halves land in different clusters, VergeOS now raises a "Wired Network on Different Cluster" alarm instead of leaving the wire silently stranded and the layer-2 link broken. Wired partner networks are now strictly co-located during power-on and migration where possible.
- **Large firewall rulesets no longer mark a vnet unresponsive.** Action-triggered firewall rule refreshes now run asynchronously, so a network applying thousands of rules no longer stalls its heartbeat and gets flagged unresponsive and power-cycled. Only one refresh runs per vnet at a time, and per-rule processing yields so other work continues to be scheduled during very large rulesets.
- **NIC multi-queue now enabled on hotplug.** Hotplugging a NIC onto a VM with multi-queue enabled now correctly configures multiple receive and transmit queues in the guest, matching the behavior of a NIC present at power-on.
- **Raised NIC limit for tenant nodes.** Tenant nodes (and other non-VM machines) can now attach up to 255 NICs, up from the previous blanket 31-NIC cap, supporting the L2 tenant networks feature that needs to attach many interfaces. The 31-NIC limit is retained for VMs.
- **DHCP broadcast option for dynamic external networks.** Added an opt-in option (off by default) that makes a dynamic external network's DHCP client request broadcast replies. This lets networks behind cable/ISP DHCP servers that only answer broadcast-flagged BOOTP requests obtain a lease, with default behavior unchanged.
- **Advanced network options collected into a collapsible section.** The network form now groups less-frequently-used options — probe/statistics, tracing, mirror logs, rate limiting, proxy, PXE, and VXLAN multicast — into a collapsible Advanced card placed after the Network DHCP section, matching the pattern used on the VM page. DHCP-specific options appear only when the network IP type is Dynamic.
- **VLAN load balancing bond modes for external networks.** Added software bond modes to VergeFabric External Networks beyond the existing active-backup mode, starting with Balance-SLB (source load balancing), which rebalances VM traffic across physical uplinks by measured per-source-MAC load with no switch-side configuration required. This delivers both redundancy and bandwidth aggregation without guest OS configuration.
- **Additional networking fixes.** A node-level fabric disconnection is now recorded in the system log, the alarm for a disconnected core fabric NIC now identifies which NIC lost link, the WireGuard dashboard now indicates when the network has rules waiting to be applied, and powering on a network with no interface network no longer floods the logs with errors.

### VMware / Veeam / oVirt Integration

- **VMware backup transfers are significantly faster.** The VMware service now uses asynchronous NFC I/O buffers (nfcAio) for NBD transfers, alongside broader performance tuning when retrieving VM lists.
- **VMware tags and categories are now carried across with imported backups.** Tag and category associations are preserved on import, tag and category descriptions are imported with the objects, tags that share a name but belong to different categories are kept distinct, and a category's "one tag per object" cardinality is mapped to Single Tag Selection.
- **The oVirt SSO endpoint now enforces two-factor authentication.** Password-only logins through the oVirt-compatible OAuth endpoint are rejected for accounts with TOTP enabled, matching the standard interactive login path.
- **Fixed the UUID not being preserved when restoring an oVirt VM over its source.** Restoring a VM back over itself previously produced a new UUID and broke subsequent Veeam backup jobs; the original UUID is now retained.
- **Fixed restores of VMs with special characters in their names.** Restoring such a VM to a tenant no longer fails with a null-value error, and the translated name shown in Veeam is now handled consistently.
- **VMware imports can now flag the QEMU Guest Agent per batch.** When importing a batch of VMs whose guest OS already has the agent installed, the Guest Agent setting can be applied at creation time for the whole batch rather than per VM afterwards.
- **OVA and VMware imports no longer select a deprecated machine type.** Imported VMs with a SCSI controller are created with a current machine type instead of a deprecated Q35 version, including when cloning from OVF and VMX sources.

### Users, Security & Access Control

- **Introduced a dedicated Super Users group to manage physical access.** Physical-access capability (console, BMC/IPMI, and hardware-level operations) is now governed by membership in a Super Users group rather than by a standalone user flag. The existing physical-access toggle is retained for backwards compatibility, but it now simply adds or removes the user from that group, and granting it no longer implicitly confers built-in administrator permissions.
- **Deleted users no longer leave orphaned VM favorites behind.** When a user was deleted and later recreated with the same name, their profile previously inherited the favorite VMs from the deleted account. Favorite records are now cleaned up when either the user or the favorite VM is removed.
- **The warning shown when deleting a user now only appears when that user actually owns VMs**, and the owned VMs are listed. Deleting multiple users expands this warning across all affected accounts.
- **Added a configurable idle session timeout for shell and SSH sessions.** Administrators can now set an idle timeout for CLI sessions via an advanced system setting, supporting hardening requirements such as CIS, DISA STIG, and NIST 800-53 session-termination controls. Sessions default to remaining open until this setting is configured.
- **Fixed a spurious failed-login error for auth-source users.** Logging in to the CLI via SSH or the console as an authentication-source user no longer records a failed-login error for a successful login.

### Alarms & Monitoring

- **Raised an alarm when system snapshots are held well past their expiration.** A snapshot that should have expired but is being retained — for example due to the minimum-snapshot setting or a non-redundant system — now generates an alarm so it can be investigated.
- **Fixed snoozed alarms permanently showing as snoozed in the alarms list view.** Once a snooze period expired, the alarm correctly reappeared on its dashboard, but the overall alarms list continued to display it as snoozed until the page was reloaded.
- **Acknowledging a snoozable alarm now suspends it indefinitely.** Acknowledging an alarm previously snoozed it only for the maximum snooze period; it now remains acknowledged permanently while still being visible in the list.
- **Added per-core CPU utilization to the UI.** Node CPU views now break utilization down by individual physical core, making it possible to spot a single pegged core, NUMA imbalance, or a runaway service without SSHing to the node and running a third-party tool.

### Time Sync

- **PTP (Precision Time Protocol) support.** VergeOS can now enable PTP on the host and pass the kvmclock parameter through to guests, allowing guests that support PTP to synchronize accurately to the host clock. This extends the earlier PTP startup work into full end-to-end support.
- **Time sync status on the time dashboard.** The Time Settings dashboard now shows time sync status for each node for both NTP and PTP, and raises an alarm when a node has been out of sync for more than two minutes. NTP settings for Max Clocks, Min Clocks, and Min Sane were also added.

### User Interface & Files

- **Enhanced table views with resizable and reorderable columns.** Column widths and ordering can now be adjusted and are retained per browser via local storage. Resetting a view restores both the sizing/order and the hide/show column state.
- **The UI is now usable at 1024×768.** Dashboards previously clipped their panes at low resolutions with a scrollbar that could not reach the hidden content — a common problem when working through a BMC virtual console (iDRAC, iLO, IPMI). Layouts now reflow so the full UI remains reachable at small viewport sizes.
- **Fixed Tags column rendering in list views.** The Tags column now displays all tags that fit the available column width rather than capping the list at five, handles tags whose names contain commas correctly, and no longer misdirects clicks on the overflow indicator to an unrelated tag.
- **Subtenants now correctly inherit themes they have been granted access to.** A subtenant created under a tenant with read-only access to a host theme previously did not pick up the theme's styling; it now renders consistently with its parent.
- **The node serial console is now resizable.** A control in the console window lets physical-access users set the console dimensions, and the chosen size persists in the browser. The console page also enforces a hard maximum size so it cannot be sized beyond the browser window.
- **Improved SR-IOV resource group rule editing.** Administrators can now select which nodes supply SR-IOV devices without having to choose "None" and force a driver reload on every node in the system.
- **Added a Count field for USB devices shared to a tenant.** USB passthrough device assignments now support selecting multiple devices, matching the behavior of other passthrough types.
- **Fixed file-access filters.** Filtering in the tenant file access view now returns correct results instead of ignoring the selected criteria.
- **Added a breadcrumb showing the file when viewing references.** The references view now indicates which file it belongs to, and clearly distinguishes a file that has no references rather than showing a blank list.
- **Added an audit log entry when a file is given to a tenant.** Adding a file to a tenant now records what was added, when, and by whom — useful for tracking sensitive file transfers.
- **Expired and deleted public file links no longer remain usable.** Previously, a public link could still be used to download the file after it was deleted or after its expiration passed. Links now stop working as intended, and the associated audit log entry for an expired link now reads "Link Expired" rather than "Link Deleted."
- **Fixed capitalization of CPU and RAM usage history labels** for consistency across the usage pages.
- **Fixed webhook retries being silently ignored.** Webhook deliveries now honor the configured retry count instead of making exactly one attempt regardless of the setting.
- **Fixed loader spinner behavior.** The branded spinner now renders above page content rather than behind text, and now appears when an action is applied to more than one selected item rather than only for single-item actions.
- **Additional UI fixes.** The API Documentation page no longer loads empty, the NVIDIA device list on a node now shows only that node's devices, the guest information card no longer collapses after clicking Show More, and in-product Product Guide links now point to the new documentation site at docs.verge.io.

### Recipes, Tenants & Sites

- **Recipes remain editable after a referenced object is deleted.** Previously, if an object referenced by a recipe (such as a network) was deleted, the VM or object built from that recipe became permanently unmodifiable. Recipe-tracked fields can now be edited even when a referenced object no longer exists.
- **Fixed recipe questions being attached to the wrong recipe.** Cloned questions could carry a section belonging to a different recipe, so the same question appeared on one recipe and was missing from the other — and the affected recipe could not remove it. Questions are now validated against their recipe and section.
- **A sync destination that is not actively syncing now shows as "Idle" instead of "Offline."** The previous wording implied the sync was broken or non-functional, prompting unnecessary troubleshooting when the destination was healthy and simply waiting for its next scheduled run.
- **Fixed remote snapshot expiration edits on the remote site not persisting.** Changing a remote snapshot's expiration now updates the remote expiration record alongside the local edit, so the value no longer reverts on the next refresh.
- **Changed how tenant snapshots are cleaned up within system snapshots**, improving consistency of snapshot cleanup during site and system operations.

### System Stability & Performance

- **Fixed a controller crash when backup replication filled storage.** The controller now handles out-of-space conditions on a backup system gracefully instead of crashing and taking production down with it, preventing any cascading outages seen during site-to-site replication.
- **Fixed fabric heartbeat failures on systems with many networks.** Reworked the fabric so it processes topology changes quickly enough to keep up when a node accumulates hundreds of networks. Previously a node with too many vxlan devices could miss the heartbeat window, get fenced, and cascade the failure across the cluster as its workloads migrated.
- **Fixed the appserver unexpectedly exiting on update or node1 reboot.** Addressed appserver shutdown timeouts observed across several builds; shutdown timeouts are now clearly reported as such and stale shutdown messages are cleared.
- **Fixed tenant migrations getting stuck during an upgrade.** If tenant nodes updated out of order, they could fail to migrate workloads back once the upgrade started, leaving a node looping in maintenance.
- **Fixed an intermittent stale file handle error on the core network during updates.** The condition could appear while a system was updating and leave a node's database in a corrupt state; it no longer occurs.
- **Fixed a group create/delete race condition.** A group created within a few seconds of a group deletion could never accept members while appearing healthy in every field. Group membership state is now correct.
