---
title: "VMware Data Transport Methods: vDDK and VM Proxy"
slug: vmware-data-transport-methods
author: VergeOS Documentation Team
date: 2026-12-21T12:00:00.000Z
semantic_keywords:
  - "VMware service backup data transport method vDDK VM proxy"
  - "back up import VMware VMs without vDDK"
  - "single VM proxy vs proxy fleet ESXi hosts"
  - "verge-proxy NBD port 10809 hot-add"
  - "proxy did not answer NBD"
use_cases:
  - choose_vmware_transport_method
  - configure_vmware_vm_proxy
  - deploy_vmware_proxy_fleet
  - secure_vmware_proxy_traffic
  - troubleshoot_vmware_vm_proxy
categories:
  - Backup and DR
  - VMware
editor: markdown
dateCreated: 2026-12-21T12:00:00.000Z
description: >-
  Compare the vDDK and VM proxy methods for moving data between VMware and
  VergeOS, choose one for a VMware service, and configure the VM proxy.
tags:
  - vmware
  - backup
  - import
  - migration
  - restore
  - vddk
  - vm proxy
  - esxi
  - vcenter
---

# VMware Data Transport Methods: vDDK and VM Proxy

A VMware service copies virtual disk data from VMware to VergeOS for backups and imports, and from VergeOS to VMware for restores. Each VMware service uses one of two transport methods to move that data: **vDDK** or **VM proxy**. This article explains why there are two methods, when to choose each one, and how to configure the VM proxy.

{% hint style="info" %}
The VM proxy method is available in VergeOS 27.1 and later. Earlier versions use the vDDK method.
{% endhint %}

## Why there are two methods

The VMware service was originally built on the vDDK (Virtual Disk Development Kit), a VMware library for reading and writing virtual disks. VMware no longer makes the vDDK readily available as a public download, so it is not an option for every environment.

VergeOS 27.1 adds the VM proxy method, which does not use the vDDK. It moves data through a small helper VM that runs on your ESXi hosts, so you can back up, import, and restore VMware VMs when the vDDK is not available.

## Choose a method

| Your situation | Method |
| --- | --- |
| The vDDK is available for your environment | **vDDK** (preferred). It provides better performance and needs no helper VMs on your ESXi hosts. |
| The vDDK is not available for your environment | **VM proxy** |

The method is set separately for each VMware service, and you can change it later.

## Compare the methods

The transport method changes only how disk data moves. Snapshots, changed block tracking (CBT), full and differential backups, schedules, retries, imports, and restores work the same with both methods.

| | vDDK | VM proxy |
| --- | --- | --- |
| **Performance** | Better | Lower than vDDK |
| **Requires the vDDK** | Yes | No |
| **Helper VMs on ESXi** | None | One or more small, diskless Linux VMs |
| **Disk data path** | Between the VMware service and the ESXi hosts, over TCP 902 | Between the VMware service and the proxy VMs, over TCP 10809 |
| **Parallel transfers** | **Max concurrent VM backups** setting | **Max concurrent VM backups** setting, which also sets the number of proxies. Each proxy moves one disk at a time. |
| **Encryption of disk data** | Built in | Optional TLS or mutual TLS (off by default) |

## How the VM proxy works

```mermaid
flowchart LR
    subgraph esxi["VMware ESXi host"]
        SNAP["Snapshot disk of source VM"] -->|"hot-add"| PROXY["Proxy VM"]
    end
    subgraph verge["VergeOS"]
        SVC["VMware service"] --> VSAN["vSAN"]
    end
    PROXY -->|"NBD, TCP 10809"| SVC
```

During a backup:

1. VMware takes a snapshot of the source VM, the same as with the vDDK method.
2. VergeOS temporarily attaches (hot-adds) the snapshot disk to the proxy VM.
3. The proxy VM shares the disk as a read-only network block device (NBD).
4. The VMware service reads the data that it needs from the proxy, such as only the changed blocks for a differential backup, and stores it in the vSAN.

Restores to VMware also use the proxy, with data moving from VergeOS to VMware.

VergeOS can create the proxy VMs, power them on and off, and restart a proxy that stops responding.

## Choose a proxy deployment mode

The VM proxy method has two deployment modes.

| Your situation | Mode |
| --- | --- |
| One ESXi host | ***Single VM proxy*** |
| You want to deploy and manage the proxy VM yourself in vCenter | ***Single VM proxy*** |
| The proxy needs a fixed address, for example for firewall rules | ***Single VM proxy*** |
| Multiple ESXi hosts, especially with vSphere HA or DRS | ***Proxy fleet*** |
| You want VergeOS to deploy and address the proxies on every host | ***Proxy fleet*** |

- **Single VM proxy:** You specify the proxy's name, ESXi host, and IP address. VergeOS can deploy the proxy, or you can deploy it yourself.
- **Proxy fleet:** VergeOS deploys proxies on each ESXi host as they are needed, and the proxies get their addresses from DHCP. Each VM is backed up through a proxy on its own host. If a VM moves to another host, the next backup uses a proxy on the new host, and you do not need to change the configuration.

## Configure the VM proxy

### Prerequisites

- A VMware service that is powered on and connected to vCenter (recommended) or to a single ESXi host. See the [VMware Backup/DR Guide](vmwarebackupdrguide.md).
- A completed **Refresh VMs** operation on the service, so that VergeOS has discovered the ESXi hosts. <!-- VERIFY: does Refresh VMs also discover the ESXi hosts, or is there a separate refresh action? -->
- Network access between the VMware service and the proxy VMs on TCP port **10809**. You cannot change this port.
- A datastore and a port group on each ESXi host that will run a proxy.
- For ***Proxy fleet***, a DHCP server on the port group that the proxies use.

### Select the VM proxy method

1. Navigate to **Import/Export** > **VMware Services** and double-click the service.
2. Click **Edit** on the left menu.
3. Set **Backup data transport method** to ***VM proxy***. This setting applies to both backups and restores. <!-- VERIFY: which value is the default for new services, and is the field also on the New Service form? -->
4. Set **VM Proxy deployment mode** to ***Single VM proxy*** or ***Proxy fleet***.
5. Complete the fields for the mode that you selected, as described in the sections below.
6. Review [the number of proxies](#set-the-number-of-proxies) and, if you need encryption, [the TLS options](#encrypt-proxy-traffic-optional).
7. Click **Submit**.
8. Run a [manual backup](vmwarebackupdrguide.md#to-perform-a-manual-vm-backup) of one VM to test the configuration. If a proxy does not exist yet, VergeOS deploys it when the backup starts.

### Single VM proxy settings

| Field | Description |
| --- | --- |
| **VM proxy name** | Name of the proxy VM in vCenter. The default is `verge-proxy`. |
| **Proxy host (ESXi)** | ESXi host that runs the proxy. Hot-add is most reliable when the proxy and the source VM are on the same host. |
| **Proxy IP (NBD listener)** | Address of the proxy, such as `10.10.10.50`. Enter an IP address or hostname, or the full network string in the format `ip/prefix,gateway,dns1,,mtu`. If you enter only an IP address, an auto-deployed proxy uses a `/24` subnet. <!-- VERIFY: is the empty position between dns1 and mtu a second DNS server? --> |
| **Proxy boot ISO**, **datastore**, **network**, **vCPUs**, and **RAM** | Used when VergeOS deploys the proxy. If you deploy the proxy yourself, VergeOS uses the existing VM that matches **VM proxy name**. |

### Proxy fleet settings

You do not enter a proxy name, host, or IP address in this mode.

| Field | Description |
| --- | --- |
| **Proxy boot ISO (datastore path)** | Datastore path of the proxy ISO, such as `[Datastore_1] verge-proxy.iso`. <!-- VERIFY: does VergeOS copy the bundled ISO to the datastore, or must the administrator upload it first? --> |
| **Proxy datastore** | Datastore for the proxy VMs. |
| **Proxy network (port group)** | Port group for the proxy NICs. The default is `VM Network`. |
| **Proxy vCPUs** / **RAM** | Size of each proxy. The defaults are 2 vCPUs and 2048 MB. |

After VergeOS deploys the proxies, they appear on the read-only **VM Proxies** page.

### Set the number of proxies

Each proxy moves one disk at a time, so the **Max concurrent VM backups** and **Max concurrent VM restores** settings also control how many proxies VergeOS deploys on each ESXi host. <!-- VERIFY: when the two settings differ, which one sets the proxy count? -->

- The default is `4`, which allows up to four proxies per host.
- A value of `0` means no limit on concurrent jobs, but VergeOS never deploys more than eight proxies per host.

Make sure that each ESXi host has enough free resources. For example, four proxies at the default size use 8 vCPUs and 8 GB of RAM on a host. In a four-host cluster, the default setting allows up to 16 parallel transfers.

<!-- VERIFY: Single VM proxy mode. The source notes say VergeOS deploys additional proxies for the extra slots, but also describe one proxy running one disk at a time. With the default of 4, does Single mode deploy four proxies? If so, how do the additional proxies get IP addresses? -->

### Encrypt proxy traffic (optional)

By default, data between the proxy VMs and VergeOS is **not encrypted**. To encrypt it, enable one of these options:

- **Use TLS for NBD:** Encrypts the data.
- **Require client cert for NBD (mTLS):** Encrypts the data and also requires the VMware service to identify itself to the proxy with a certificate. This option turns on TLS automatically.

VergeOS creates and installs the certificates. You do not need to generate or copy any files.

## Operate the VM proxy

- **Proxy power state:** Proxies stay powered on between jobs so that the next job can start immediately. To free the resources, enable **Power off proxy after job**. VergeOS then powers off the proxy after each successful job, and the next job takes approximately 1–2 minutes longer to start.
- **Multiple VMware services:** More than one VMware service can use the same vCenter and the same proxies. A service does not use a proxy while another service is using it, and does not delete another service's active snapshot.

## Troubleshooting

{% hint style="warning" %}
**Common Issues**

- **The job log says that the proxy "did not answer NBD":**
  - Make sure that the proxy address and port group are correct.
  - Make sure that TCP 10809 is open between the VMware service and the proxy VM.
  - In ***Proxy fleet*** mode, make sure that the proxy received an address from DHCP.
- **The job log says that a proxy "is busy by another" service:** Another VMware service is using the proxy. Wait for that job to finish, or schedule the jobs at different times.
- **VergeOS rejects the proxy address when you save:** Check the format of **Proxy IP (NBD listener)**. See [Single VM proxy settings](#single-vm-proxy-settings).
- **The Proxy host (ESXi) list is empty:** Refresh the service so that VergeOS discovers the ESXi hosts, and then edit the settings again.
{% endhint %}

## Additional Resources

- [VMware Backup/DR Guide](vmwarebackupdrguide.md)
- [Importing VMs from VMware Service Backup Jobs](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/import-from-vmware)
- [VMware Import Scans Succeed but File Downloads Fail](vmware-import-downloads-fail-server-refused.md)
- [Configuring VMware Service VM NIC IPv4 Settings](../networking/vmware-service-vm-nic-ipv4-configuration.md)

{% hint style="info" %}
**Need Help?**

If you need further assistance or have any questions about this article, please contact the [VergeOS Support Team](https://app.gitbook.com/s/uJc5d3O7cwI7qD8muSyG/support-and-services).
{% endhint %}
