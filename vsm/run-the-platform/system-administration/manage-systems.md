---
title: "Manage Systems"
description: "Check a System's connection, pause it, and keep VSM's credentials on it current from the System workspace."
semantic_keywords:
  - "VSM System workspace credentials"
  - "validate VergeOS System connectivity VSM"
  - "recover VSM administrative key"
  - "rotate VSM credentials on System"
  - "re-trust changed certificate VSM"
use_cases:
  - validate_system_connectivity
  - disable_or_enable_system
  - review_credential_expiry
  - recover_administrative_key
  - rotate_system_credentials
  - retrust_changed_certificate
tags:
  - vsm
  - systems
  - credentials
  - api-keys
  - certificates
  - connectivity
  - vergeos
categories:
  - VSM
  - System Administration
---

# Manage Systems

After onboarding, manage each System from its workspace: check its connection, pause it, and keep VSM's credentials on it current.

**Applies to:** Both

**Required role:** Any role with the System in scope can view it. Credential, edit, and disable operations require platform administrator at global scope.

## Find a System

Open **Manage > Systems**. Sort by **System**, **Health**, **Clusters**, **Nodes**, **VMs**, or **Version**. Health sorts the most urgent first: offline, degraded, pending, onboarding, healthy, then disabled. The table shows 50 Systems per page.

Select a System to open its workspace:

- **Summary**: URL, version, inventory counts, and how recent the data is.
- **Credentials**: VSM's keys on the System, their health and expiry, and lifecycle controls.
- **Relationships**: clusters and tenants on the System.
- **Capacity & performance**: capacity evidence and links to metrics.
- **Alerts**: current conditions affecting the System.
- **Activity & audit**: VergeOS tasks, VSM actions, and audit entries for the System.
- **Protection**: snapshots, replication, backup, and coverage evidence.
- **Lifecycle**: version and update readiness.

## Validate connectivity

Select **Validate** to test the saved URL and credential and refresh the connection evidence. Do this after network, DNS, certificate, or VergeOS changes. Validation does not run a full inventory synchronization.

## Edit or disable a System

- **Edit** changes VSM's own information about the System, such as its display details.
- **Disable System** pauses management and synchronization without deleting history or anything on the System. See [Disable, offboard, or delete a System](remove-a-system.md).

## Credentials

VSM holds three keys on each System, each for one purpose: administrative (actions), inventory sync (read-only), and metrics (read-only, used by the exporter). VSM never reuses a key for another purpose.

### Review credential expiry

Open **Settings > Credentials** to see every credential's expiry in one place.

- Counts at the top group credentials by **Expired**, **0–30 days**, **31–60 days**, **61–90 days**, **Later**, and **No expiry recorded**.
- **Outbound — managed System keys** lists VSM's keys on your Systems. Select **Manage** to open that System's **Credentials** section.
- **Inbound — service accounts and API tokens** lists tokens other tools use to call VSM. Select **Open service accounts** to manage them.
- **Not recorded** means VSM has no expiry date for that credential, for example because the key was created before VSM recorded expiry. It does not mean the credential never expires. Rotate it to record a new expiry.

Rotate keys before they reach **Renewal due**, and after any suspected exposure.

### Rotate a credential

1. In the System's **Credentials** section, select **Rotate** on the credential.
2. Review the preview, type the confirmation, and confirm.
3. Follow the action until it succeeds. VSM keeps the old key until the new one works.

**Verify:** the action reports the replacement promoted and the old key revoked, and the next inventory or metrics collection succeeds. For the metrics key, also confirm fresh metrics arrive in **Settings > Metrics & logs**.

### Credentials rejected

- **Credentials rejected** means the System no longer accepts VSM's inventory sync key, for example after the key was deleted on the System or the System was restored from a snapshot taken before onboarding. Rotate the key.
- **Metrics key rejected** means the System no longer accepts the metrics key. VSM stops that System's exporter so it stops retrying, and collects no metrics until you rotate the metrics key. VSM does not restart a stopped exporter by itself, even if the key works again later.

After you fix it, select **Validate**, or wait about a minute, for the status and Alert to clear.

### Recover the administrative key

Use this when VSM's administrative key is missing or no longer valid.

1. In VergeOS, create a temporary Admin API key owned by a full System administrator. Do not paste it into chat, logs, or tickets.
2. In the System's **Credentials** section, select **Recover administrative key**.
3. Enter the key, review the VSM user and key the preview names, and confirm.
4. Follow the action until it reports the administrative credential recovered.

VSM checks your key first. **Review recovery** refuses, and nothing starts, if the System rejects your key or VSM cannot reach or identify the System. It also refuses if VSM's administrative user no longer exists on the System.

**Verify:** **Validate** succeeds, an inventory sync and an action both succeed, and **Credentials** shows a new administrative expiry 365 days out.

Recovery creates a new key for VSM's own user; it cannot recreate that user. The user can be gone, for example, because the System was restored from a snapshot taken before onboarding, or someone deleted `vsm-admin`. Then recovery refuses with "VSM's administrative user (VergeOS user N) no longer exists on this System", or a running recovery ends with `administrative_recovery_user_missing`. In that case:

1. [Offboard the System](remove-a-system.md#offboard-a-system). Turn on **System is permanently offline** if VSM's keys no longer work.
2. Delete the System.
3. [Onboard it again](onboard-a-system.md).

| Recovery outcome | What to do |
| --- | --- |
| `administrative_recovery_user_missing` | Offboard, delete, and onboard again. |
| `administrative_recovery_authentication_failed` | Retry with a valid Admin API key, or offboard. |
| `administrative_recovery_needs_attention` | Retry with a fresh Admin API key, or offboard. |

A failed recovery never blocks offboarding. Until you retry recovery or offboard, **Rotate** and **Re-trust changed certificate** are refused.

A disabled System cannot be enabled if the System rejects VSM's administrative key. In that case, offboard it with **System is permanently offline**, delete it, and onboard it again. **Recover administrative key** is not available on a disabled System.

### Re-trust a changed certificate

If you onboarded a System by trusting its self-signed certificate fingerprint, VSM stops connecting when that certificate changes. A legitimate certificate replacement causes this, but so can interception or the wrong endpoint.

1. Confirm the certificate change with the System owner through a trusted channel, and get the new SHA-256 fingerprint.
2. In the System's **Credentials** section, select **Re-trust changed certificate**.
3. Compare the old and new fingerprints in the preview. Confirm only if the new fingerprint matches the one you verified.
4. Follow the action until it completes. VSM saves the new fingerprint, restarts the exporter, and verifies API, inventory, and metrics access.

**Verify:** **Validate** succeeds, inventory and health timestamps advance, and fresh metrics arrive for the System.

## Recover an action whose workflow stopped

Onboarding, offboarding, removal, administrative key recovery, credential rotation, and certificate re-trust run as background workflows. If one stops before recording an outcome, for example during a database outage, its action stays **Running** and raises an Alert after an hour.

**Required role:** Platform administrator

1. Open the action and select **Cancel**. VSM marks it **Failed** with the reason that the workflow stopped. Any setup, offboarding, recovery, or re-trust it left in progress moves to **Needs attention**. A re-trust that had not yet saved the new certificate moves to **Failed** so you can start it again.
2. Check the System; the workflow may have changed it before it stopped.
3. Retry or clean up from the System's setup, offboarding, or **Credentials** page.
