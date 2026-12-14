---
title: "Supported VergeOS versions"
description: "The VergeOS releases that VSM supports on managed Systems; check before you onboard a System or upgrade VergeOS."
semantic_keywords:
  - "VSM supported VergeOS versions"
  - "VergeOS release compatibility with VSM"
  - "check VergeOS version before onboarding System"
use_cases:
  - check_supported_vergeos_version
  - plan_vergeos_upgrade
  - onboard_vergeos_system
tags:
  - vsm
  - vergeos
  - compatibility
  - supported-versions
  - requirements
categories:
  - VSM
  - Deployment
---

# Supported VergeOS versions

VergeOS Multi System Manager (VSM) supports managed Systems running the VergeOS releases in the table below. Check a System's version against this table before you onboard it, and before you upgrade VergeOS on a System that VSM already manages.

**Applies to:** Both

## Supported releases

| VergeOS release | Status | Notes |
| --- | --- | --- |
| 26.2 | Supported | |
| 26.1 | Supported from 26.1.7 | Builds earlier than 26.1.7 have not been qualified. |
| 26.0 | Not supported | Not qualified. |
| 4.13.4.2 and earlier | Not supported | The VSM metrics exporter cannot connect to these releases, so onboarding cannot complete the **Metrics** gate. |

VSM 1.1.1 deploys metrics exporter 2.1.3 by default.

On 26.2 and later, onboarding creates a VSM-owned group, `vsm-admin-group`, on the System and adds the `vsm-admin` user to it. On 26.1, onboarding grants permissions to `vsm-admin` directly. A System keeps the method it was onboarded with, including after a VergeOS upgrade.

## What was qualified

"Supported" means a live System on that release passed these checks:

- guided onboarding, including credential provisioning and the **Connected**, **Credentials**, **Inventory**, **Metrics**, and **Logs** gates;
- inventory, health, and alarm sync;
- metrics from the per-System exporter;
- remote syslog log collection.

On 26.1, fresh onboarding was qualified on 26.1.7. A 26.1.8 System that VSM already managed passed the sync, metrics, and logs checks.

The **Configuration** gate runs only when you select a configuration baseline. It was not part of this qualification.

A VergeOS release that is not in this table is not supported until it is added here. VSM may connect to and sync from an unlisted release. Use this table to decide support even when discovery or sync succeeds.

## Related

- [Onboard a System](../../run-the-platform/system-administration/onboard-a-system.md)
- [Lifecycle](../../run-the-platform/maintenance-and-monitoring/lifecycle.md)
