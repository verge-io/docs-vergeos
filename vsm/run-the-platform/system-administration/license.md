---
title: "Manage the VSM license"
description: "Install, renew, and monitor the license for your VSM installation, which is separate from the licenses on managed VergeOS Systems."
semantic_keywords:
  - "install VSM license file vsml"
  - "VSM license grace period node cap"
  - "VSM usage reporting air-gapped snapshot"
  - "check-in license lease VSM"
  - "VSM update entitlement license"
use_cases:
  - install_or_renew_vsm_license
  - check_license_capacity_before_onboarding
  - respond_to_license_grace
  - export_usage_snapshot_for_renewal
  - troubleshoot_license_errors
tags:
  - vsm
  - license
  - licensing
  - grace-period
  - usage-reporting
  - air-gapped
  - node-cap
  - entitlement
categories:
  - VSM
  - System Administration
---

# Manage the VSM license

Install, renew, and monitor the license for your VSM installation. The VSM license is separate from the licenses on your managed VergeOS Systems.

**Applies to:** Both

**Required role:** Platform administrator at global scope

Open **Settings > License**, follow the **Manage license** link in a license notice, or go to `https://<vsm-domain>/settings/license`.

## Check capacity before onboarding

Without an installed artifact, VSM runs offline in the two-physical-node free tier. The cap is the aggregate across managed Systems, not a per-System cap. The **License and usage** card shows physical usage, cap, and capacity reserved by pending onboarding attempts. Virtual nodes do not consume capacity.

- Offline and disabled Systems retain their last verified physical counts. Disabling a System is not a way to free licensed capacity.
- Previously unverified nodes consume admission capacity until classified. Refresh inventory to resolve the warning; do not estimate or edit the count.
- Preflight discovers the incoming System's actual physical count. A tenant endpoint is rejected; connect to the full System endpoint instead.
- Preflight classifies an existing System before calculating relocation or replacement growth. At-cap relocation/replacement can proceed when the retained nodes are already counted and the incoming count adds no capacity.
- Prepare reserves capacity transactionally, and retry rediscovers the count. Only one operation can claim the same incumbent's retained-node credit. Cancel abandoned attempts to release their reservations. A replacement keeps capacity reserved while the incumbent is removed.
- An incoming System that would exceed capacity is rejected immediately. Grace never grants extra onboarding capacity.

## Install or renew

1. Obtain the signed `.vsml` file from your licensing contact. Keep a protected copy of the original artifact for recovery. A distribution download token is not a license file.
2. In **Install license** or **Replace license**, select **Choose license file**, or paste the complete signed text into **License artifact**. Files must be at most 8 KiB; do not paste the issuer's JSON history record.
3. Select **Install or replace license**.
4. Confirm the customer, node cap, run entitlement, **Updates and support through**, license/issuance identity, and resulting status. A renewal should show the new issuance sequence under the same license ID.
5. If it remains in grace or degraded state, check both run expiry and node usage. A renewal must cover the actual fleet as well as the intended dates.

Licenses come in three classes, shown as **License class** in **Settings > License**:

| Class | How it works |
| --- | --- |
| **Check-in** (default for new and renewed licenses) | Works on one installation at a time. Installing it contacts the license issuer to obtain a 30-day lease before the license replaces anything; VSM waits up to 20 seconds. VSM renews the lease daily. Needs HTTPS access to the license issuer, `vsm-lic.vergeos.com` (`licensing.verge-demo.com` before 1.1.1). |
| **Bound to this installation** | Works disconnected. It is signed to this installation's **Installation key fingerprint**; copy the fingerprint from **Settings > License** and send it to your licensing contact. A bound license for a different fingerprint is refused. |
| **Legacy** | A license issued before license classes existed. It installs offline as before. |

Renewing a check-in license keeps its lease, so the renewal installs without contacting the issuer. If a check-in license can't reach the issuer, the install fails with the reason. The current license stays in force; ask for a bound license instead. Invalid replacements and older sequences for the same license leave the current license unchanged. Replacement and its audit record commit together.

Enter licenses in the web Settings page; the appliance TUI displays status but does not accept licenses.

Annual dates expire at the displayed instant. A date-only value such as `2027-09-08` means **00:00 UTC at the start of September 8**, not the end of that day. Ask the issuer to correct dates rather than editing the signed file. An installation-ID mismatch is a warning to reconcile with the issuer; it does not block operations. A bound license is tied to the installation key fingerprint, not the installation ID.

## Respond to grace or degradation

Annual expiry, synchronized over-cap physical usage and, for a check-in license, a lapsed or missing check-in lease start grace. Its length comes from the signed license (30 days by default). The annual clock starts at the signed expiry, and the over-cap clock starts at the first persisted observation. If both apply, the earlier deadline wins. New-System admission is blocked as soon as either condition occurs.

After grace, new managed-System mutations and queued mutations that have not started dispatch are rejected. Bulk requests are checked before child actions start. Already-dispatched work finishes. Reads, inventory sync, health, alarms, metrics, logs, license replacement, credential/certificate recovery, access administration, and System removal remain available under normal RBAC.

A check-in lease lapses when VSM can't reach the license issuer for 30 days. It lapses immediately when the issuer refuses a renewal, for example because the same license is running on another installation. Restore issuer connectivity, contact VergeIO support, or replace the license with a bound license.

Install an eligible renewal or remove unneeded Systems through the normal [System removal procedure](remove-a-system.md) to get within capacity. If the annual term expired, reducing usage alone does not renew it. Refresh the license page and verify **compliant** before preparing failed managed actions again. Restarting VSM does not reset grace.

## Updates and maintenance

Run entitlement and update entitlement are separate. A perpetual license continues running after maintenance lapses. Update checks compare a release's signed publication timestamp to **Updates and support through**. A release published on or before that instant remains entitled even if installed later. An unlicensed installation must fit the free tier, including unknown nodes, to update. Removing a paid license from an oversized fleet does not unlock updates.

On the appliance, VSM checks entitlement before it backs up or installs an update; see [Update VSM on the appliance](../appliance/updates.md). If an update is refused, keep the failure code and obtain a renewal or a release your license already covers.

## Usage reporting and air-gapped renewals

In **Usage reporting**, choose one of these modes. Changes apply without a rollout:

| Mode | Behavior |
| --- | --- |
| **Connected — send usage** | VSM sends a signed report to `vsm-lic.vergeos.com` (`licensing.verge-demo.com` before 1.1.1) each day. Check **Last successful report** and the displayed reason when delivery needs attention. |
| **Disabled — no reporting egress** | No automatic reporting traffic; manual export remains available. |
| **Air-gapped — export usage** | No automatic reporting traffic; use an exported snapshot for your licensing contact. |

Select **Download signed usage snapshot** and transfer the `.vsmu` file to your licensing contact through the approved support channel. It contains installation identity, product version, node/System counts, entitlement/status, and the public reporting key. It excludes System names, addresses, VM details, credentials, and license artifact bytes. A report-delivery failure does not start grace or change the license's run entitlement.

**Connected** is the default on both appliance and Kubernetes installations. Upgrading an appliance moves it to **Connected** unless an administrator chose a different mode in **Settings > License**; that choice is kept. Air-gapped Kubernetes installations that set `license.reportingMode=air_gapped` keep it.

A connected installation, including on the free tier, registers with the license issuer on its first report, within an hour of connected mode taking effect. No enrollment step is needed. Until then, **Last successful report** shows **Waiting for first report (within an hour)**. An installation that was switched off for weeks or months resumes reporting when it starts again, with no action from you or your licensing contact.

When delivery fails, Settings shows a fixed reason and what to do. Examples are "VSM can't reach the license issuer" and "The issuer has a different reporting key for this installation". A delivery failure never changes local license entitlement. VSM retries temporary issuer and network failures automatically. After a failure is fixed, the next daily report resumes delivery; operators cannot redrive a dead-lettered usage report.

If you reinstall VSM and reuse its installation ID without restoring its database, the installation has a new reporting key and the issuer refuses it. Contact VergeIO support to re-pin the key. Restoring a database backup keeps the key, so reporting continues.

For renewal, your licensing contact imports the snapshot and returns a renewed `.vsml` file for you to install. If an older snapshot was already imported, export a fresh one; a replayed snapshot is rejected. The `.vsmu` snapshot is not a license; never install it in place of the `.vsml` file.

## Removal, backup, and troubleshooting

**Remove license** requires typing `REMOVE` and is audited. It returns VSM to the two-node free tier, subject to its normal capacity/grace rules. Retain your original `.vsml` before removing it.

Removing a check-in license, or replacing it with a different license, releases its seat with the license issuer. You can then install it on another installation. The release is sent in the background and retried. Keep the old installation connected until the release completes. If the new installation reports that the seat is still active, wait for the retry or contact VergeIO support.

Backups must preserve the database's artifact, check-in lease, grace anchors, clock high-water mark, reporting key, and installation identity, plus the matching credential master-key Secret. A restored database does not restart grace. A restored check-in installation renews from its older lease once and continues. Restoring the same backup a second time after it has run is treated as a copied installation; contact VergeIO support to clear it.

Correct clock synchronization if **Clock rollback detected** appears; do not clear stored anchors. If Settings reports that the database clock is ahead of the last verified license time, check the database host clock. If it is wrong, correct it; licensing re-evaluates without a new license. If it is right (for example, after VSM was offline across a deadline), the status is accurate. A clock left wrong for days can still require a renewal; contact VergeIO support.

| Error or warning | Action |
| --- | --- |
| `license_node_cap_exceeded` | Review physical/unknown/reserved counts. Cancel abandoned attempts, remove unneeded Systems, or obtain a larger cap. Competing replacements cannot share incumbent credit. |
| `license_expired` / `license_degraded` | Review run dates and usage, install the needed renewal, then prepare a fresh action. |
| Invalid or superseded artifact | Use the complete issuer-generated file and latest issuance. The rejected replacement has not removed the prior license. |
| `license_activation_failed` | The check-in license was not installed; the current license is unchanged. Follow the displayed reason: restore connectivity to the license issuer or request a bound license; if the license is active on another installation, remove it there or contact VergeIO support. |
| `license_activation_timeout` | The license issuer did not answer within 20 seconds. Install the same file again; a late answer is kept. |
| `license_installation_mismatch` | The bound license was signed to a different installation key fingerprint. Send the fingerprint from **Settings > License** to your licensing contact for a corrected license. |
| `license_requires_newer_release` | The appliance refused an older update bundle because the installed license needs a newer VSM release. Install this release or a later one. |
| `update_entitlement_lapsed` / `free_tier_exceeded` | Renew update coverage or select an entitled release; confirm free-tier usage if no license is installed. |
| License status unavailable / verifier unavailable | Check API health and the installed verifier with your deployment administrator; this is not proof of expiry. |
