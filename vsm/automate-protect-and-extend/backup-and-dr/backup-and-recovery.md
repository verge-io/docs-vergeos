---
title: "Back up VSM and check upgrades"
description: "What to back up to keep VSM recoverable, and the checks to run after an upgrade."
semantic_keywords:
  - "what to back up for VSM recovery"
  - "VSM PostgreSQL database backup"
  - "VSM checks after upgrade"
use_cases:
  - back_up_vsm_database
  - identify_recovery_data
  - verify_after_upgrade
tags:
  - vsm
  - backup
  - disaster-recovery
  - postgresql
  - upgrade
  - kubernetes
categories:
  - VSM
  - Backup and DR
---

# Back up VSM and check upgrades

**Applies to:** Both

**Required role:** Platform administrator, plus deployment access (appliance shell or Kubernetes)

## What to protect

VSM's record of your fleet is its PostgreSQL database. It holds Systems and their encrypted credentials, access bindings, actions, audit history, and native accounts. It also holds settings, the installed license and its state, and the usage reporting key.

Two other items are equally important:

- **The credential master key.** It decrypts System credentials and stored secrets such as the single sign-on client secret. A database restored without the matching key starts, but every System credential must be entered again. Store the key separately from database backups.
- **The installation identity.** Changing it makes existing resources appear to belong to a different installation.

Metrics, logs, in-flight workflow history, and the cache are not part of the standard backup. Metrics and logs refill from your Systems; history inside the retention window is lost unless you back up those volumes yourself. Users sign in again after a restore.

How to back up:

- **Appliance:** nightly backups include all of the above. See [Back up and restore the appliance](backup-and-restore.md).
- **Kubernetes:** see [Back up VSM](../../plan-and-deploy/implementation-guide/kubernetes.md#back-up-vsm).

A restored license does not restart grace. Restoring the same backup a second time after it has run is treated as a copied installation; contact VergeIO support to clear it.

## After an upgrade

Check these after every VSM upgrade:

- [ ] **Settings > License** shows the expected node cap, dates, and status.
- [ ] `https://<vsm-domain>/health` responds, and **Settings > Health & diagnostics** shows all components healthy.
- [ ] Local sign-in and sign-out work, and single sign-on works if you use it.
- [ ] **Overview** loads without unexpected stale or partial-coverage banners.
- [ ] **Validate** succeeds for one System.
- [ ] An inventory search returns expected results.
- [ ] A metrics query and a log search return fresh data.
- [ ] No actions are stuck in pending or running.
- [ ] A non-administrator can run an action on a System where they are **System administrator**, and is refused on one where they are **Read only**.
- [ ] **Settings > Metrics & logs** shows exporters healthy. Reconcile out-of-date exporters if the release changed the exporter image.
- [ ] **Settings > Identity & certificates** shows current status with the expected DNS name, certificate, and outbound CAs.
- [ ] If you use an outbound proxy, **Settings > Outbound proxy** shows the expected configuration, and single sign-on, the AI provider test, and a notification test succeed through it.
- [ ] **Appliance:** **Settings > Updates** shows the new version and a completed latest operation, with no unexpected **Appliance restart required** notice.
- [ ] **Appliance:** a new pre-update backup exists in `/var/lib/vsm/backups` and has been copied off the appliance.
- [ ] Scheduled backups and off-platform copies still run.
