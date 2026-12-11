---
title: "System administration"
description: "Tasks for platform administrators: configure VSM, control access, onboard Systems, and keep VSM recoverable."
semantic_keywords:
  - "VSM platform administrator first-time setup"
  - "VSM system administration checklist"
  - "configure VSM after first sign-in"
use_cases:
  - complete_first_time_administration
  - find_platform_administration_tasks
  - plan_vsm_setup_order
tags:
  - vsm
  - system-administration
  - platform-administrator
  - first-time-setup
  - settings
  - onboarding
categories:
  - VSM
  - System Administration
---

# System administration

These pages are for platform administrators who configure VSM, control access, onboard Systems, and keep VSM recoverable.

## First-time administration

After you can sign in as `vsmadmin`:

1. Open **Settings > Health & diagnostics** and confirm components are healthy. See [Check VSM health](../maintenance-and-monitoring/health.md).
2. Open **Settings > General & advanced** and review the setup checklist and runtime settings. See [Settings and runtime configuration](settings.md).
3. If VSM must use a proxy to reach your identity provider, AI provider, or notification destinations, configure it first.
4. [Install your license](license.md) if your fleet has more than two physical nodes.
5. [Configure single sign-on](../authentication/single-sign-on.md) and test it.
6. Create System groups and tags, then [grant access](../authentication/access.md) and test it with a non-administrator account.
7. Optionally, create a [configuration baseline](configuration-baselines.md).
8. [Onboard a System](onboard-a-system.md). Start with a non-critical one.
9. Set up [notifications](../../automate-protect-and-extend/automation/notifications.md), [Alert policies](../../automate-protect-and-extend/automation/alert-policies.md), and [metric history](../maintenance-and-monitoring/metric-history.md).
10. Confirm backups and record owners for upgrades, certificate rotation, credential recovery, and disaster recovery. See [Back up VSM and check upgrades](../../automate-protect-and-extend/backup-and-dr/backup-and-recovery.md).
