---
title: Database Best Practices
slug: database-best-practices
description: >-
  Check virtual disk settings, memory, drivers, and scheduled tasks for Windows
  database VMs. Protect SQL Server data during backups and migrations.
author: VergeOS Documentation Team
date: 2026-12-18
semantic_keywords:
  - Windows database VM performance
  - SQL Server transaction log Strict Fsync
  - SQL Server memory and VirtIO drivers
  - Microsoft Defender antivirus exclusions
use_cases:
  - optimize_database_vm_performance
  - configure_windows_for_database_workloads
  - tune_disk_io_for_sql_server
  - allocate_cpu_memory_for_database_vm
tags:
  - sql
  - database
  - windows
  - virtual-machines
categories:
  - Best Practices
editor: markdown
dateCreated: 2022-09-01T17:00:25.460Z
---

# Database Best Practices for Windows VMs

Use this checklist when you set up or migrate a Windows database VM.

If queries or transactions already take too long, start with [Reduce I/O Latency for Database VMs](../storage-vsan/database-io-latency.md). It shows how to compare Windows disk latency with activity on the vSAN tier.

## Check the data and log disks

{% hint style="warning" %}
Leave **Strict Fsync** at **System Default** on data and transaction log disks unless VergeOS Support directs you to change it. Keep the database settings that protect committed transactions.
{% endhint %}

**Strict Fsync** controls how the vSAN handles metadata writes for a virtual disk (vDisk). **System Default** follows the vSAN configuration. If you select **Off**, the disk keeps that override even if the system default changes.

1. On the VM dashboard, select **Drives**.
2. Select the vDisk that contains the transaction log. Click **Edit**.
3. Expand **Advanced** and check **Strict Fsync**. For a shared disk, check the setting on the primary disk.
4. If you followed earlier advice to turn off **Strict Fsync** for log disks, select **System Default** and click **Submit**. If you are unsure why a disk has an override, check with your administrator or VergeOS Support before you change it.
5. Repeat the check for the other log and data disks.

See [Virtual Machine Drives](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/vm-drives) for the available disk settings.

## Size the VM for peak use

- **CPU** — Check CPU use on the VM and its host during the busiest period. If several VMs compete for CPU time, test the database on a less busy host before you add virtual CPUs.
- **Memory** — Leave enough RAM for Windows, backup software, and other processes. For SQL Server, review [`max server memory (MB)`](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-memory-server-configuration-options). Some SQL Server components use memory outside this limit.
- **Drivers** — Use VirtIO network drivers when the guest supports them. Before you update storage drivers, check [VirtIO-Win driver compatibility with SQL Server](../virtual-machines/virtio-win-mssql-compatibility.md).

## Check scheduled tasks and antivirus scans

If the slowdown occurs at the same time each day, compare it with the schedules for backups, virus scans, and [Windows drive optimization](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/defrag). If jobs overlap peak use, move one job to a quieter period and measure again.

Keep antivirus protection enabled. Review [Microsoft's SQL Server antivirus guidance](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/security/antivirus-and-sql-server) with your security team. Limit exclusions to the files, folders, and processes that apply to your installation.

## Protect backups and encrypted databases

- Keep a backup copy off site. Test a restore on a separate system before you migrate. For SQL Server, follow [Microsoft's backup and restore guidance](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases).
- Keep encryption enabled during migration. If you move a database that uses Transparent Data Encryption (TDE) to another SQL Server instance, [transfer the certificate and private key or configure the asymmetric key](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/move-a-tde-protected-database-to-another-sql-server) before you restore the database.
