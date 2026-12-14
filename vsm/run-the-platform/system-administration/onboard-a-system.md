---
title: "Onboard a System"
description: "Connect a VergeOS System to VSM: prerequisites, the onboarding steps, what VSM creates on the System, and how to resolve a failed gate."
semantic_keywords:
  - "VSM onboard VergeOS system API key"
  - "VSM onboarding failed gate resume setup"
  - "move VergeOS System to new address VSM"
  - "VSM onboarding TLS certificate verification"
  - "System managed by another VSM installation"
use_cases:
  - onboard_vergeos_system
  - resolve_failed_onboarding_gate
  - offboard_failed_onboarding_attempt
  - move_system_to_new_address
  - resolve_system_ownership_conflict
tags:
  - vsm
  - onboarding
  - vergeos
  - api-keys
  - tls
  - telemetry
  - configuration-baselines
  - systems
categories:
  - VSM
  - System Administration
---

# Onboard a System

Onboarding connects a VergeOS System to VSM. VSM discovers the System, creates its own purpose-bound users and keys on the System, and configures metrics and log collection. It optionally applies a configuration baseline and proves each data path before the System becomes available.

**Applies to:** Both

**Required role:** Platform administrator at global scope

Onboarding is mandatory for managed Systems. It discovers the System, creates purpose-bound identities and keys, and configures telemetry. It optionally assigns and applies a configuration baseline and proves the data paths before making the System available.

## Before you begin

You need:

- a System running a [supported VergeOS release](../../plan-and-deploy/implementation-guide/supported-versions.md);
- the System's HTTPS origin, such as `https://verge.example.com`, with no additional path;
- administrative access to that VergeOS System;
- a temporary, write-capable API key owned by a full System administrator;
- VSM-to-System TCP 443 connectivity;
- System-to-VSM syslog TCP 8094 connectivity;
- optionally, an approved configuration baseline (you can also create one in the wizard or skip it);
- working VSM metrics, logs, database, and Temporal services;
- a compliant VSM license/free tier with enough verified node capacity, including open reservations.

To create the Admin API key in VergeOS:

1. Sign in to the target System as a full System administrator.
2. Open **System > Users** and select the administrator account that will own the temporary key.
3. Open its **API Keys** widget and select **New API Key**.
4. Give it an identifiable name and a short expiration.
5. If you use an IP allow list, include the source address VSM uses to reach the System.
6. Submit and copy the complete key immediately. VergeOS displays it only once.

The Admin API key inherits the owner's permissions. A tenant-scoped or read-only key cannot complete provisioning.

## Run guided onboarding

1. In VSM, open **Manage > Systems**.
2. Select **Add System**.
3. Enter the System URL and Admin API key.
4. Leave **Ignore invalid TLS certificate** off whenever possible.
5. Select **Connect and discover**.

VSM clears the Admin API key from the page immediately after submitting it. If the System uses a self-signed certificate, VSM displays the observed SHA-256 leaf fingerprint. Verify that fingerprint through a separate trusted channel, select **Trust this certificate**, and reconnect.

Verification can also fail for another reason, such as a hostname mismatch, an expired certificate, or an untrusted CA chain. Then discovery stops and shows the reason (`system_tls_failed`). VSM does not retry with weaker checks. Correct the certificate, endpoint, or trusted CAs, then reconnect.

VergeOS's default self-signed certificate names only `verge-api`, `yb-api`, and `localhost`. If you connect to a System by IP address, or by a DNS name the certificate does not list, verification fails with a hostname mismatch. VSM then offers no fingerprint to trust. Install a certificate on the System that names the address you use, or use **Ignore invalid TLS certificate**.

**Ignore invalid TLS certificate** disables chain, hostname, and expiry checks for both VSM and the managed exporter. Use it only as a temporary exception. Accepting a verified self-signed fingerprint is safer.

After discovery:

1. Confirm the System name, version, ID, registration classification, and existing-resource status.
2. Optionally select an approved configuration baseline, or select **Create baseline** to author one in place. Select **Skip for now** to onboard without one. A new System then reports Not monitored until a baseline is assigned under **Protect > Governance**. A relocated System keeps any baseline it already has. A relocated System also keeps its VSM users and keys. Setup verifies them at the new address instead of creating new ones.
3. Continue to **Review**. **Skip for now** goes there directly. With a baseline selected, select **Review exact changes**. The review lists the exact values that VSM writes to the System.
4. Open **View exact changes** to see every change VSM will make on the System and in VSM.
5. Select **Confirm Start onboarding** before the confirmation expires. If VSM asks for typed confirmation, type the text exactly as shown.

VSM then completes these gates in order:

| Gate          | What it proves                                                                                             |
| ------------- | ---------------------------------------------------------------------------------------------------------- |
| Connected     | The URL, identity, API authentication, and TLS posture are valid                                           |
| Credentials   | VSM-owned `vsm-admin` and `vsm-ro` identities and purpose-bound keys were provisioned and stored encrypted |
| Configuration | The selected immutable baseline was assigned and its managed values were applied or verified; skipped when no baseline was selected |
| Inventory     | A complete initial inventory synchronized into VSM                                                         |
| Metrics       | The per-System exporter is running and fresh labeled metrics arrived                                       |
| Logs          | The System's remote syslog is configured and a fresh structured event arrived, or you chose to keep an existing syslog destination and continue without VSM log coverage |

The System remains unavailable until all six gates complete. VSM deletes its local copy of the Admin API key after durable administrative credentials are stored. It does not revoke the Admin API key in VergeOS; delete or revoke that temporary key yourself after onboarding succeeds.

## Syslog conflicts

If discovery finds a foreign remote-syslog destination, VSM does not overwrite it silently. You may:

- choose **Keep existing and continue**. Onboarding completes, but VSM does not collect logs from that System; or
- choose **Replace existing and continue**, review the new immutable preview, and confirm it.

Either choice appears in the review before you confirm.

Do not replace a destination until you understand who owns it and whether the System supports the required logging integrations through another path.

## Recover a failed onboarding

Completed evidence is retained. Select **Retry failed stage**. VSM prepares a new confirmation when retrying requires another remote mutation.

Common causes are:

| Failed gate   | Likely causes                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------ |
| Connected     | Wrong URL, DNS, firewall, expired key, insufficient key permissions, or TLS mismatch                               |
| Credentials   | Conflicting `vsm-admin` or `vsm-ro` objects, expired Admin API key, or ownership mismatch                          |
| Configuration | Invalid baseline value, a named cluster missing, remote drift during confirmation, or secret reference unavailable |
| Inventory     | API pagination or read permission failure, worker/Temporal issue, or System connectivity loss                      |
| Metrics       | Exporter image pull failure, exporter credential or TLS issue, vmagent discovery, or metrics-store problem         |
| Logs          | TCP 8094 blocked, wrong advertised host, foreign destination, or VictoriaLogs ingestion issue                      |

If administrative provisioning did not complete, VSM asks for a fresh Admin API key on retry. Never rename or repurpose a credential created for a different purpose.

See [Repair a stalled onboarding](#repair-a-stalled-onboarding) for the recorded failure codes and conflict recovery.

## Preflight errors

**Connect and discover** checks the System before VSM creates anything. If it fails, nothing changed on the System.

| Error | What to do |
| --- | --- |
| `system_node_count_unknown` | Resolve connectivity or inventory discovery, then repeat preflight. |
| `tenant_onboarding_unsupported` | Onboarding a tenant is not supported. Add the parent VergeOS System instead. No managed provisioning occurs for the rejected tenant. |
| `system_eligibility_unverified` | Verify connectivity and access to System identity fields, then repeat preflight. Missing or malformed classification is never treated as physical. |
| `system_managed_by_another_vsm` | Offboard the System from the owning VSM, or deliberately remove only VSM resources verified to be stale in VergeOS. Then repeat preflight with the Admin API key. VSM does not take over or delete the foreign identities. |
| `system_management_conflict` | The message names the `vsm-admin` or `vsm-ro` user whose ownership VSM could not verify, or says the `vsm-admin-group` group has unexpected members or settings. Remove or rename the user, or review the group, in VergeOS, then repeat preflight. |
| `system_relocation_blocked` | A relocation keeps the System's stored VSM users and keys. Finish, discard, or offboard the earlier setup of this System, or offboard a System whose credentials VSM no longer fully holds, then repeat preflight at the new address. |
| `system_authentication_failed` | The System rejected the Admin API key. Create a new Admin API key in VergeOS and repeat preflight. |
| `system_connection_failed` | Restore DNS, firewall, and network connectivity to the System, then retry. The Admin API key is not the problem. At Review, VSM keeps the key it holds, so select Review again once the System answers. |
| `system_tls_failed` | The System certificate failed verification and VSM could not offer a fingerprint to trust. Follow the displayed reason: use an endpoint named in the certificate, replace an expired certificate, or add the issuing CA under **Settings > Identity & certificates > Outbound trusted CAs (connections from VSM)**. Then repeat preflight. |
| `license_node_cap_exceeded` | Not enough licensed capacity. See [Manage the VSM license](license.md). |

## Repair a stalled onboarding

When onboarding stops at a gate, the attempt shows **Needs attention**. Completed gates keep their evidence.

1. Open the onboarding attempt from **Manage > Systems** or from its action.
2. Read the failed gate and the recorded failure. Do not redo completed steps by hand.
3. Fix the cause, then select **Resume setup** and review the new preview.
4. If VSM asks for the Admin API key, enter it. Enter a *different* key only when the heading reads **Enter a new Admin API key.** This heading means the System refused the key itself.
5. Confirm, and follow the action through the remaining gates.

Resuming is safe to repeat. VSM reconciles resources it created and stops on anything it does not recognize, without touching your own users or keys.

### Recorded failure codes

The **Actions** drawer for the failed **System onboarding** action shows **Failed stage**, **Failure code**, **Failed operation**, and **System response** (the HTTP status). VSM never stores the System's response text.

| Code                                                                                  | Meaning                                                                                                                                                  |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `remote_rejected`                                                                     | The System refused the request with a 4xx status other than 401/403. Setup had already connected, so check the System's API log for the named operation. |
| `remote_auth_rejected`                                                                | The System refused VSM's key (401/403). Check the Admin API key's rights.                                                                                |
| `remote_server_error`                                                                 | The System returned a 5xx status. Retry; check the System's API log if it repeats.                                                                       |
| `remote_unreachable`                                                                  | The named operation got no response. Restore connectivity, then retry.                                                                                   |
| `group_conflict`, `user_name_conflict`, `user_ownership_mismatch`, `api_key_conflict` | A reserved VSM object on the System was not created by this setup or no longer matches it.                                                               |
| `permission_mismatch`                                                                 | VSM's permissions on the System differ from what setup expects.                                                                                          |
| `read_only_group_membership`                                                          | The read-only service user (`vsm-ro`) belongs to a group. Remove it from every group in VergeOS, then retry.                                             |
| `stored_credential_conflict`                                                          | VSM stores a credential this attempt did not record. Don't remove VSM users or keys in VergeOS; cancel, then use the System's **Credentials** section.   |
| `bootstrap_unavailable`                                                               | The Admin API key VSM held for the attempt expired or was discarded; enter it again.                                                                     |
| `user_create_rejected`, `user_create_unresolved`                                      | The service-user create was rejected, or its outcome could not be confirmed.                                                                             |
| `unclassified`                                                                        | Any other failure; the stage and operation still show where setup stopped.                                                                               |

Every recorded code names the failed operation as well. Attempts that failed before this evidence was recorded show only the stage.

When the credentials gate fails, VSM discards the Admin API key it held, so **Resume setup** asks for it again. The reconnect heading names what failed. Enter a different key only when the heading is **Enter a new Admin API key.** This heading appears when the System refused the Admin API key itself (`remote_auth_rejected` or `user_create_rejected` with HTTP 401 or 403). Otherwise any valid Admin API key works, including the one used before, once the named cause is fixed.

### Discard a failed attempt

An attempt for a new System can fail or be canceled and leave nothing on the System. The workspace then shows **Discard attempt** (or **Cancel setup** on the reconnect form). Discarding removes the provisional System, releases its reserved license capacity, and records the cleanup in the audit log.

VSM refuses to discard when:

- the attempt moves or replaces an existing System;
- VSM already stored an administrative credential (see the next section); or
- a VSM user may still exist on the System. Enter the Admin API key again and resume so VSM can remove it.

### Offboard a failed attempt that stored credentials

Once VSM stores its administrative key, the attempt owns VSM users, API keys, a metrics exporter, and possibly syslog settings. **Resume setup** retries from that evidence. The retry may not finish, for example because the VSM users were deleted on the System. Then select **Offboard System** in the setup panel (or on the System's **Credentials** section):

- With a customer Admin API key, offboarding removes the VSM users and restores syslog if setup changed it.
- Without System access (VSM's key is rejected or the System is unreachable), offboarding removes only VSM's exporter, telemetry registration, and stored credentials, and records which VSM users remain on the System.

This also applies to a confirmed run that was canceled. Offboarding leaves syslog alone if setup never changed it.

Either way, VSM removes the exporter, the onboarding attempt ends as canceled, its license reservation is released, and the System becomes disabled. Then delete it as for any offboarded System ([Remove a System](remove-a-system.md)).

## Move a System to a new address

If a System VSM already manages moves to a new URL, onboard it again at the new URL. VSM recognizes the same System ID and treats the attempt as a move. A move keeps the System's history, access bindings, inventory, and VSM's users and keys on the System. VSM verifies its stored keys at the new URL, then moves metrics and log collection. Your Admin API key is not used, and a failed move never removes the System's credentials.

Preflight refuses a move with `system_relocation_blocked`, before anything changes, when:

- VSM has not finished onboarding the System at its previous address. Open that setup from **Manage > Systems** and resume or discard it, or offboard the System if setup stored credentials. Then start again at the new address.
- VSM no longer holds all three of the System's credentials (administrative, inventory sync, and metrics). Offboard the System from its **Credentials** section, then onboard it at the new address.

If VSM's stored keys are rejected at the new URL, [recover the administrative key or rotate the rejected credential](manage-systems.md#credentials), then retry setup.

## System is managed by another VSM installation

Preflight reports `system_managed_by_another_vsm` when VSM's reserved users on the System belong to another VSM installation, and `system_management_conflict` when VSM cannot verify who owns them. Nothing is created or changed.

1. If the other VSM is still authoritative, offboard the System there. Verify that its owned identities and telemetry configuration were removed.
2. If the other VSM no longer exists, inspect the reserved resources in VergeOS. Remove only those independently verified to be stale. VSM does not automate this takeover decision.
3. Restart preflight with the Admin API key.
