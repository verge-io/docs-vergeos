---
title: vSAN Encryption Information
slug: vsan-encryption-information
author: VergeOS Documentation Team
date: 2023-01-24T19:18:29.667Z
semantic_keywords:
  - vsan aes256 encryption configuration
  - usb encryption key controller boot
  - verify vsan encryption status
  - site sync encryption defaults
use_cases:
  - verify_vsan_encryption_status
  - understand_encryption_boot_options
  - configure_usb_encryption_keys
  - review_site_sync_encryption
categories:
  - vSAN
editor: markdown
dateCreated: 2022-08-25T17:23:10.582Z
description: >-
  Overview of vSAN encryption in VergeOS, including AES256 encryption
  verification, USB key boot configuration, password-based startup, site
  sync encryption defaults, and performance impact.
tags:
  - encryption
  - vsan
---

# vSAN Encryption Information

You can confirm that the vSAN has encryption enabled by navigating to **Nodes> Node 1> Drives** and then **double-clicking on the first drive** in the list.  The **Encrypted** checkbox is checked if the Vsan is encrypted.

* Encryption for the vSAN is configured **during the initial installation only**.
* Data is encrypted using AES256
* System startup on an encrypted system can be configured two different ways:
  1. The most common method is by having encryption keys written to a USB drive during the initial installation. In this scenario, these drives are typically plugged into the first two nodes of an encrypted system to boot normally. All other nodes do not require them, as Node 1 and Node 2 are the controller nodes. The USB drive does not require much storage at all, less than 1GB.
  2. If the controller nodes do not have USB encryption keys connected, the system will prompt an operator to type the proper encryption password to complete the power-up process.
* Default encryption is set for all snapshot synchronizations through a site-sync.

{% hint style="info" %}
**Information about encrypting a Site Synchronization can be found in the** [**Product Guide**](https://app.gitbook.com/s/sppYQkyIET58BuAo0kqm/backup-and-dr/sync-configuration)
{% endhint %}

## Performance

VergeOS uses hardware acceleration on the CPU for encryption when the processor provides it. Most current data center processors have dedicated encryption hardware. With that hardware, encryption usually keeps up with drive speed.

If the CPU has no dedicated encryption instructions, VergeOS uses vector hardware on the CPU instead. This fallback is the same on AMD and Intel. Performance can be lower than with dedicated encryption hardware.

Older or edge hardware can use more CPU for encryption.

The sizing recommendation for a storage node is one physical core per disk. That ratio uses physical cores, not threads. That recommendation already includes hashing and encryption. On a dedicated storage node, the performance impact is usually not noticeable.

On an HCI node with high CPU use, encryption can have a noticeable impact because guest VMs share the encryption hardware on the CPU. SSL/TLS workloads are an example of those guest VMs.

The impact depends on storage speed. On very fast NVMe drives (around 10 GB/s), encryption can add more overhead than on standard drives. On standard drives (around 400-500 MB/s), encryption usually keeps up. The effect on those drives is usually not noticeable.

***

{% hint style="info" %}
**Document Information**

* Last Updated: 2024-09-03
* VergeOS Version: 4.12.6
{% endhint %}
