---
title: Reduce I/O Latency for Database VMs
slug: database-io-latency
description: >-
  Find out when database I/O crosses the Core Fabric. Check VM placement,
  vSAN tier activity, and database settings before you change your storage layout.
author: VergeOS Documentation Team
date: 2026-12-18
semantic_keywords:
  - SQL Server slow commits WRITELOG
  - PostgreSQL checkpoint write latency
  - MongoDB WiredTiger cache
  - MySQL InnoDB I/O capacity
  - vSAN data locality and storage contention
use_cases:
  - plan_database_vm_placement
  - troubleshoot_database_io_latency
categories:
  - vSAN
  - Troubleshooting
tags:
  - vsan
  - performance
  - database
  - latency
  - virtual-machines
---

# Reduce I/O Latency for Database VMs

A backup can run at full speed while customers wait for an order confirmation. The backup depends on throughput, or how much data moves each second. The order may depend on how long one transaction log write takes. That delay is **I/O latency**.

Before you put a database VM into service, simulate the peak workload. Include other jobs that use the same storage. If the application already runs slowly, start with the operation that users wait for.

## Check where the VM reads and writes

Suppose two storage-only nodes supply Tier 2. A SQL Server VM runs on a separate compute node. Its data and log files are on Tier 2 virtual disks (vDisks).

- The vSAN read cache can supply a block that the VM has read before. If the block is missing from the cache, the compute node requests it over the Core Fabric.
- Writes also cross the Core Fabric. The vSAN stores copies on separate nodes for redundancy. Write buffers can absorb short bursts. If writes continue faster than the tier can store them, the VM must wait.

The guest sees a disk. Apply NFS or SMB settings only if the guest mounts a network share for the database files.

### Check your system

1. Open the dashboard for the running VM. Record the **Host Node**. The **Preferred Node** can be different.
2. Select **Drives**. Match the database files and transaction logs to their vDisks. Record the **Preferred Tier** for each disk.
3. Go to **Infrastructure** > **vSAN Tiers**. Open the tier and select **Nodes**. Look for the VM's host in the list.
4. Return to the tier dashboard. Check the [tier status](understanding-journal-walks-and-vsan-tier-status.md) for unavailable drives or repairs. Check the free space.

If the host supplies storage to the tier, the [vSAN can read a local copy](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/storage/vsan-architecture) when one is available. This is called **data locality**. Reads of other blocks and writes to other copies still cross the fabric.

**Preferred Tier** is the first choice for storage. If the tier is unavailable or lacks space, VergeOS can use [another tier](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/storage/preferred-tiers). If you cannot see **vSAN Tiers** in a tenant, ask the provider to check placement and tier activity.

## Find what changes when the database slows down

Compare a normal period with a slow period. Match the timestamps and time zones across all measurements.

- **Application** — Record the transaction rate and response time. Include the 95th percentile (p95) if available. A p95 of 12 ms means that 95% of requests finished in 12 ms or less.
- **Windows guest** — In Performance Monitor, check `LogicalDisk` for each database volume. Multiply `Avg. Disk sec/Read` and `Avg. Disk sec/Write` by 1,000 to get milliseconds.
- **Linux guest** — Run [`iostat -xy 1`](https://man7.org/linux/man-pages/man1/iostat.1.html). Read `r_await` and `w_await` in milliseconds for each database disk. Press **Ctrl+C** to stop.
- **VergeOS** — On the tier dashboard, select **History**. Look for changes in read and write rates and I/O operations per second (IOPS). These graphs include all VMs on the tier.

| What you see | What to try first |
| --- | --- |
| Several VMs slow down when a backup or report starts on the same tier. | Run the job outside peak hours. Repeat the test with the same transaction rate. |
| Reads slow down when the VM runs on a node outside the tier. | Check the Core Fabric ports for errors, dropped packets, and congestion. Compare the switch configuration with the [network design requirements](https://app.gitbook.com/s/Q2bN3ctQdjv01GivTI08/implementation-guide/network-design). |
| Writes to the log disk slow down while data reads stay fast. | Check log flush times and the other workloads that write to the log tier. Test the log on a less busy tier with fast writes. |
| Transactions slow down but disk latency stays low. | Check query plans, lock waits, CPU use, and memory pressure before you move any disks. |

## Choose where to run the workload

Keep the current layout if it meets your response time target during peak use. Otherwise, use the test results to decide what to separate.

- **Shared drives** — If you cannot reschedule competing jobs, test a tier with drives reserved for the database. Check the drive type and measure performance under load. Tier numbers alone do not tell you the write latency.
- **Remote reads** — If reads slow down on a compute-only node, test the VM on a node that also supplies the tier. This lets the vSAN read local copies.
- **Shared CPU or memory** — A dedicated compute cluster can reduce competition for these resources. Its VMs still compete for storage if they use the same tier as other workloads.

### A two-node VergeOS cluster for SQL Server

In this example, the system uses N+1 redundancy. The vSAN keeps two copies of each data block.

1. Use two nodes that can both run VMs and supply storage. Size each node to run the required workload when the other is offline.
2. Assign matching drives on both nodes to a dedicated tier. Use this tier for the SQL Server vDisks. Keep unrelated workloads off it.
3. Run the SQL Server VMs on these nodes. If two VMs host replicas of the same database, run them on separate nodes.

When the tier is fully redundant, both nodes have a copy of every block on that tier. Either host can read locally. Writes still cross the fabric to maintain the second copy.

Check [node sizing](https://app.gitbook.com/s/Q2bN3ctQdjv01GivTI08/implementation-guide/sizing) and [vSAN redundancy requirements](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/storage/vsan-redundancy-levels) before you select the node count. Configure database replication and failover separately.

## Check the disk and database settings

Separate vDisks for data, logs, and temporary files let you measure each one and select its tier. Two vDisks on the same tier still share physical drives.

Leave **Optimize For** at **General Usage** for small transaction writes. [Large Files](../virtual-machines/optimize-for-large-files-guest-support.md) can help sequential transfers on supported guests. A large database file can still receive small writes.

{% hint style="warning" %}
Keep the database settings that protect committed transactions. Leave [**Strict Fsync**](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/virtual-machines/vm-drives) on the vDisk at **System Default** unless VergeOS Support directs you to change it. This setting is separate from the database's own controls.
{% endhint %}

Check the vendor instructions for your database version before you change a setting.

### Microsoft SQL Server

For SQL Server on Windows, check [disk settings, memory, and drivers](../system-administration/database-best-practices.md).

If SQL Server spends more time waiting for log writes (`WRITELOG`), check the log disk with [Microsoft's I/O diagnostic queries](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-sql-io-performance). If the log grows repeatedly at peak times, [preallocate space for the log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/manage-the-size-of-the-transaction-log-file). Set `FILEGROWTH` in fixed increments.

### PostgreSQL

If write latency increases during checkpoints, check the server log for frequent checkpoint warnings. Review [`max_wal_size` and `checkpoint_completion_target`](https://www.postgresql.org/docs/current/wal-configuration.html). A larger write-ahead log (WAL) can reduce the number of checkpoints. Allow for more disk space and a longer recovery time. Keep [`fsync`](https://www.postgresql.org/docs/current/runtime-config-wal.html) on.

### MongoDB with WiredTiger

If disk reads increase, check `wiredTiger.cache` in `serverStatus` for page reads and evictions. Leave memory for the guest file system cache. For one `mongod` per VM, start with the default cache size. Review [MongoDB's production notes](https://www.mongodb.com/docs/manual/administration/production-notes/) before you change `storage.wiredTiger.engineConfig.cacheSizeGB`.

### MySQL with InnoDB

If background writes fall behind, review [`innodb_io_capacity` and `innodb_io_capacity_max`](https://dev.mysql.com/doc/refman/8.4/en/innodb-configuring-io-capacity.html). Use the IOPS that the VM can sustain while other workloads run. The peak IOPS of the entire tier can be much higher.

## Verify the result

Change one item at a time. Run the same workload through the full peak period. Compare response time and disk latency at the same transaction rate. Check that other VMs still meet their targets.

If you need help, send VergeOS Support the VM name, host node, vDisk names, tiers, and database version. Include the start and end times, time zone, tier history, guest measurements, and the results of each test.
