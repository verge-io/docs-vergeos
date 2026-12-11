---
title: "Install the VSM appliance"
description: "Deploy VSM as a single virtual machine: requirements, image verification, import, first boot, and securing the initial credentials."
semantic_keywords:
  - "install VSM appliance virtual machine"
  - "VSM appliance requirements download verify image"
  - "import VSM appliance VergeOS vSphere Proxmox Hyper-V"
  - "VSM appliance first boot console password"
  - "add first VergeOS System to VSM appliance"
use_cases:
  - install_vsm_appliance
  - verify_appliance_image
  - import_appliance_vm
  - complete_first_boot
  - secure_initial_credentials
  - add_first_vergeos_system
tags:
  - vsm
  - appliance
  - installation
  - virtual-machine
  - first-boot
  - qcow2
  - credentials
  - deployment
categories:
  - VSM
  - Deployment
---

# Install the VSM appliance

The VergeOS Multi System Manager (VSM) appliance is the fastest way to deploy VSM. It is one virtual machine that contains Debian 13, an embedded k3s Kubernetes cluster, VSM, telemetry services, PostgreSQL, and native local authentication. You don't need an existing Kubernetes cluster or internet access.

The appliance is a single-node deployment. Use it when operational simplicity matters more than infrastructure-level high availability. If you need a multi-node platform or external databases and telemetry stores, [install VSM on Kubernetes](kubernetes.md) instead.

**Applies to:** Appliance

## What you need

### Compute and storage

Allocate at least:

| Resource     | Minimum |
| ------------ | ------: |
| Virtual CPUs |       8 |
| Memory       |  32 GiB |
| Disk         | 200 GiB |

Thin-provisioned storage is supported. Inventory, metrics, and logs grow with fleet size and retention, so monitor real consumption after you add Systems.

These minimums are not a supported fleet-size limit. Of the 200 GiB disk, the appliance budgets 116 GiB for persistent services, including 80 GiB for metrics. The operating system, images, staging, backups, filesystem overhead, and a 20 GiB reserve use the rest. To add capacity later, see [Grow appliance storage](../../run-the-platform/appliance/storage.md).

### Network access

Place the appliance on a management network with stable addressing, DNS, and time synchronization. The following paths must be open:

| Source                    | Destination         |     Port | Purpose                                    |
| ------------------------- | ------------------- | -------: | ------------------------------------------ |
| Administrator browser     | VSM appliance       |  TCP 443 | Web interface and API                      |
| VSM appliance             | Each VergeOS System |  TCP 443 | Inventory, validation, and managed actions |
| Each VergeOS System       | VSM appliance       | TCP 8094 | Remote syslog collection                   |
| Administrator workstation | VSM appliance       |   TCP 22 | SSH administration (enabled by default)    |

Outbound internet access is optional. Allow HTTPS and DNS egress only for the features you use:

- an external identity provider for single sign-on (OIDC);
- a hosted AI provider for the assistant;
- notification delivery (webhook, Slack, Microsoft Teams);
- daily VSM release checks and update downloads in **Settings > Updates**;
- Debian security updates for the appliance operating system.

First boot needs none of these. If outbound traffic must pass through an HTTP proxy, see [Configure an outbound proxy](../../run-the-platform/appliance/outbound-proxy.md). Connections from the appliance to managed VergeOS Systems always use the direct path.

Use a DNS name for the appliance whenever possible. If you start with an IP address and change it later, you must update the appliance identity and every redirect that uses it.

## Download and verify the appliance

Your release package contains two builds of the same appliance image. Choose the one your platform imports natively:

- `vsm-appliance-<version>.ova` for VMware vSphere or ESXi, VergeOS, and other OVF-based platforms;
- `vsm-appliance-<version>.qcow2` for Proxmox, KVM, QEMU, and other platforms that boot qcow2 disks directly.

Each image has a `.sha256` checksum file beside it, and the package includes a manifest of the exact container image digests. Keep these files with your release records.

Before you import, verify that the image was not corrupted or replaced:

```bash
sha256sum -c vsm-appliance-<version>.<ova|qcow2>.sha256
```

On macOS, use:

```bash
shasum -a 256 -c vsm-appliance-<version>.<ova|qcow2>.sha256
```

If verification fails, do not continue. Download the files again or contact VergeIO support.

{% hint style="warning" %}
SSH is enabled from first boot with the published factory password for `admin`, and `admin` can use `sudo`. Before you power on the VM, make sure TCP 22 is blocked from untrusted networks. Keep it blocked until you [change the password](#secure-the-initial-credentials).
{% endhint %}

## Import the virtual machine

### VergeOS

1. Sign in to the VergeOS System that will host the appliance.
2. Open **Files** and upload the OVA to the vSAN.
3. Open **Virtual Machines**, select **New VM**, and choose **Import from Files**.
4. Select the uploaded OVA and submit the import.
5. Wait for all imported drives to finish expanding. Do not start the VM while the import is running.
6. Before the first start, attach the VM network interface to the management network.
7. Set **Machine Type** to the current default that VergeOS offers.
8. Enable the guest agent.
9. Start the VM and open its console.

Import the OVA as a virtual machine, not as a drive on an empty VM. A drive import expects a raw disk image and does not unpack an OVA archive.

### VMware vSphere or ESXi

1. Choose **Deploy OVF Template**.
2. Select the VSM OVA.
3. Choose the datastore and management network.
4. Review the virtual hardware and complete the wizard.
5. Optionally, set the OVF property that preconfigures the fully qualified domain name (FQDN). If you leave it blank, the appliance uses its DNS hostname when that name is fully qualified. Otherwise, it uses its IP address.
6. Start the VM and open its console.

The OVA declares the generic **Other Linux (64-bit)** guest type (`otherLinux64Guest`) so importers don't need to recognize Debian 13. Keep that guest type.

### Proxmox or another KVM platform

Use the qcow2 image directly; no conversion is required. Create a VM with UEFI firmware, virtio disk and network devices, and the QEMU guest agent enabled. Then attach the qcow2 image as the boot disk. For example, with libvirt:

```bash
virt-install --name vsm --memory 32768 --vcpus 8 --boot uefi \
  --disk vsm-appliance-<version>.qcow2,bus=virtio --import \
  --network default,model=virtio --osinfo debian13 --noautoconsole
```

On Proxmox, import the disk with `qm importdisk` and attach it as a virtio device.

The appliance needs no first-boot input: it starts with DHCP and the console shows the URL. To answer first-boot questions without a console, attach a cloud-init NoCloud seed (any volume labeled `cidata`) whose user data writes `/etc/vsm/answers.env`. The supported keys are:

| Key | Default | Meaning |
| --- | --- | --- |
| `VSM_FQDN` | The fully qualified hostname, otherwise the primary IP address | The name browsers use to reach VSM. It is also the name on the initial TLS certificate. |
| `VSM_EGRESS_PROXY_FILE` | Not set (direct connections) | Absolute path to an outbound proxy file, for an appliance that needs a proxy before anyone can reach the browser. See [Configure an outbound proxy](../../run-the-platform/appliance/outbound-proxy.md). |

Set network addressing, DNS, and time in the same cloud-init user data. Make both files owned by root with mode `0600`.

### Microsoft Hyper-V

Convert the qcow2 image to VHDX, create a Generation 2 VM, and disable Secure Boot:

```bash
qemu-img convert -f qcow2 -O vhdx vsm-appliance-<version>.qcow2 vsm.vhdx
```

Attach the disk and the management network, then start the VM.

## Complete first boot

First boot creates the embedded Kubernetes cluster, imports the packaged container images, creates application secrets, installs VSM, and starts it. Allow about ten minutes; slower storage takes longer.

The console shows live progress and then the VSM URL. If DHCP is unavailable, use the console **Network** menu to assign a static address, then follow [Change the appliance address](../../run-the-platform/appliance/identity-and-certificates.md#change-the-appliance-address).

{% hint style="warning" %}
Do not power off the VM while first boot is creating databases or applying migrations.
{% endhint %}

## Secure the initial credentials

The appliance has two administrator accounts:

- the operating system account `admin`, used for SSH, which ships with the factory password `Default1A`;
- the VSM account `vsmadmin`, whose password you create the first time you open VSM in a browser.

The VM console opens the appliance console menu without a sign-in, so protect access to the console in your hypervisor.

1. At the VM console, open **Credentials**. Select **Change console (OS) password** or **Reset console (OS) password to a random value**. The reset option shows the new password once. You can also sign in over SSH as `admin` and run `passwd`.
2. Browse to the VSM URL shown on the console, create the `vsmadmin` password, and store it in your password manager. Setup then opens the normal sign-in page.

`sudo vsm-creds` prints the appliance's first-access notes. They include the VSM URL, the factory `admin` password, and any password set with **Reset console (OS) password to a random value**. It keeps showing the factory password after you change it. **Change console (OS) password** adds only a note that the password changed; `passwd` and `vsmadmin` changes add nothing. Treat its output as a secret: keep it out of tickets, chats, and screen recordings.

## Open VSM

Browse to the `https://` URL shown on the console. A new appliance uses a self-signed TLS certificate, so the browser warns until you [install a trusted certificate](../../run-the-platform/appliance/identity-and-certificates.md#install-a-trusted-tls-certificate). Do not switch to plain HTTP to avoid the warning.

On a new installation, create the `vsmadmin` password first. Single sign-on appears on the sign-in page only after an administrator configures, tests, and enables it. See [Configure single sign-on](../../run-the-platform/authentication/single-sign-on.md).

Sign-in can loop, report an invalid redirect, or a save can fail with `origin_not_allowed`. If this occurs, check that the browser URL matches the appliance identity shown on the console. VSM accepts sign-in and changes only from `https://<appliance identity>`, not from another DNS name or the IP address.

### Verify

- The sign-in page opens at the expected `https://` address.
- You can sign in as `vsmadmin`.

## Review the VSM license

A new appliance runs in the free tier: up to two physical nodes, offline, with no activation. Before you add a larger fleet, install the license file you received. See [Manage the VSM license](../../run-the-platform/system-administration/license.md).

## Add the first VergeOS System

VSM has no fleet data until you onboard at least one System. Follow [Onboard a System](../../run-the-platform/system-administration/onboard-a-system.md).

## Installation checklist

- [ ] The image checksum matched the release checksum.
- [ ] The VM has at least 8 vCPUs, 32 GiB of memory, and a 200 GiB disk.
- [ ] Addressing, DNS, and time are stable.
- [ ] The factory `admin` password was changed, and TCP 22 is reachable only from trusted networks.
- [ ] The `vsmadmin` password is in a password manager.
- [ ] A trusted TLS certificate is installed.
- [ ] Sign-in works at the expected URL.
- [ ] At least one System passed all onboarding checks.
- [ ] Browser-to-VSM TCP 443, VSM-to-System TCP 443, and System-to-VSM TCP 8094 work.
- [ ] A backup was copied off the appliance and a restore test is scheduled. See [Back up and restore the appliance](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md).
