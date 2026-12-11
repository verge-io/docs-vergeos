---
title: "Configuration baselines"
description: "Create versioned sets of VergeOS settings, assign them to Systems, and monitor those Systems for configuration drift."
semantic_keywords:
  - "VSM configuration baseline VergeOS settings"
  - "detect VergeOS configuration drift"
  - "assign baseline to System compliance"
use_cases:
  - create_configuration_baseline
  - assign_baseline_to_system
  - review_configuration_drift
  - monitor_system_compliance
tags:
  - vsm
  - configuration-baselines
  - drift
  - compliance
  - governance
  - vergeos
categories:
  - VSM
  - System Administration
---

# Configuration baselines

A configuration baseline is a versioned set of VergeOS settings that VSM writes to a System after you confirm, then monitors for drift. Baselines are optional: Systems without one onboard normally and show configuration compliance as **Not monitored**. VSM never builds a baseline from a System's current settings.

**Applies to:** Both

**Required role:** Platform administrator at global scope to create, assign, and reapply baselines

## Create a baseline

You can create a baseline under **Protect > Governance** or directly from the onboarding wizard with **Create baseline**. Both use the same guided form:

1. Enter a lowercase key such as `production-standard`.
2. In **Guided** mode, fill in only the areas you want VSM to manage:
   - **System settings:** the approved, space-delimited NTP servers.
   - **Cluster limits:** one rule per exact cluster name with maximum RAM per VM (MB, in 1024 MB increments), maximum cores per VM, and target RAM percent.
   - **SMTP:** enabled, relay host and port, hostname, from address and name, TLS, SASL, user, and an optional `env:VSM_SMTP_<NAME>` reference for the password. Leave the password reference empty: the appliance and the standard Helm chart provide no way to supply it. If you set it and the value is missing, applying the password fails; the other fields apply.
   - **VSM System tags:** tags to apply to the System's VSM record.
3. Review **Values that will be written**. These are the exact values VSM applies to the remote System.
4. Select **Create version**.

**Advanced JSON** accepts the same definition as raw JSON for scripted or pasted baselines; it is validated against the same allowlist.

Selected baseline values are changes to the managed System, not descriptive labels. VSM shows the exact before/after values and requires confirmation before applying them. Test a new baseline on a non-production System first. VSM reports later drift but never repairs it automatically.

Baselines cannot be edited or deleted. To change one, create a new version with the same key, review the differences, then assign the new version. This preserves an auditable history.

## Review compliance and drift

Open **Protect > Governance** to review baseline assignment and drift.

- **Compliant** means the observed managed values match the assigned baseline.
- **Drifted** means one or more exact values differ.
- **Unknown** means VSM cannot make a current determination.
- **Not monitored** means the required evidence source is not configured.

Select **History** to inspect assignments, observations, applies, and failures. For a drifted System, **Reapply** creates a managed action and requires typed confirmation. Never treat missing or stale evidence as compliance.
