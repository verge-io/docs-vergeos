---
title: "Review protection"
description: "Review snapshot, replication, backup, and recovery relationships across your Systems and the evidence behind each state."
semantic_keywords:
  - "VSM snapshot replication backup status"
  - "VSM recovery relationships Systems"
  - "VSM protection evidence"
use_cases:
  - review_protection_status
  - check_replication_relationships
  - verify_backup_evidence
tags:
  - vsm
  - protection
  - snapshots
  - replication
  - backup
  - recovery
categories:
  - VSM
  - Operations
---

# Review protection

Open **Protect > Protection** for snapshot, replication, backup, and recovery relationships.

**Applies to:** Both

A protected state requires both configured relationships and fresh evidence. Look for:

- missing protection on critical workloads;
- stale snapshots or replications;
- failed or paused relationships;
- insufficient recovery-point coverage;
- a source marked not monitored or unknown.

Use the System or resource deep link to inspect contributors. Protection evidence does not replace an actual restore test.

VM-level System Snapshot coverage can show **Unknown** unless an administrator turns on [automatic System Snapshot discovery](../system-administration/settings.md#automatic-system-snapshot-discovery).
