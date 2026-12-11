---
title: "Grow appliance storage"
description: "Add disk capacity to the appliance when VSM reports storage pressure or you expect fleet growth or longer retention."
semantic_keywords:
  - "grow VSM appliance disk"
  - "VSM appliance storage pressure"
  - "add appliance disk capacity retention"
use_cases:
  - grow_appliance_storage
  - resolve_storage_pressure
  - plan_retention_capacity
tags:
  - vsm
  - appliance
  - storage
  - disk
  - capacity
categories:
  - VSM
  - Appliance
---

# Grow appliance storage

Add disk capacity when VSM reports storage pressure or when you expect fleet growth or longer retention.

**Applies to:** Appliance

**Required role:** Hypervisor administrator, and console access to the appliance

## How storage is used

The appliance keeps a free-space reserve of 10 percent of its disk. Log, queue, backup, and update budgets grow with the disk size. For example, at 400 GiB the reserve is 40 GiB and backup staging is 16 GiB.

As free space approaches the reserve, VictoriaMetrics and VictoriaLogs stop accepting new data (at 1.25 times the reserve). Below the reserve, backups and updates refuse to stage, but services keep running. Kubernetes evicts pods only when less than 5 GiB is free, and stops about 30 seconds after at least 7 GiB is free again.

## Steps

1. Take a hypervisor snapshot or full-disk backup of the VM.
2. In your hypervisor, enlarge the existing appliance virtual disk. Attaching a second disk does not add space.
3. In the appliance console, open **OS security updates**, press **r**, and type `REBOOT`. During startup the appliance grows its data partition and raises the service budgets. The operating system and boot partitions keep their size.

## Verify

- **Settings > Health & diagnostics** shows the larger host storage and no storage pressure.
- From the console shell, `df -h / /var/lib/vsm-data` shows the larger data filesystem. Appliances without a separate data partition show only `/`.

If the budgets do not grow, the appliance retries automatically. If the problem continues, [collect a support bundle](../maintenance-and-monitoring/support-bundles.md) and contact support.

## Undo or recover

You cannot shrink the disk. To return to the earlier size, restore the snapshot you took in step 1.
