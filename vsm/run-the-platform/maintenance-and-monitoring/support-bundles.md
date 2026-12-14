---
title: "Collect diagnostics for support"
description: "Collect a support bundle of logs, status, and configuration summaries for VergeIO support, from the web interface or the appliance console."
semantic_keywords:
  - "VSM support bundle collect"
  - "VSM diagnostics appliance console"
  - "VSM send logs to VergeIO support"
use_cases:
  - collect_support_bundle
  - collect_bundle_from_console
  - clean_up_support_bundle
  - troubleshoot_bundle_collection
tags:
  - vsm
  - support-bundle
  - diagnostics
  - support
  - appliance
  - logs
categories:
  - VSM
  - Maintenance and Monitoring
---

# Collect diagnostics for support

A support bundle is an archive of logs, status, and configuration summaries that VergeIO support uses to diagnose a problem. Collecting one does not repair, restart, or change VSM. VSM never uploads a bundle; you download it and share it.

**Applies to:** Both

**Required role:** Platform administrator at global scope for web collection. Authorized console or SSH access for appliance console collection.

## What a bundle contains

| Deployment | Contents |
| --- | --- |
| Appliance | Host evidence (operating system, packages, storage, update and recovery state, service journals, network configuration, the TLS certificate's names and issuer but never its key), Kubernetes status and events, and pod logs for the last 24 hours |
| Kubernetes | Workload, service, and PersistentVolumeClaim summaries, pod events, and recent current and previous container logs from the VSM namespace only. It does not collect other Helm releases, the exporter namespace, node host files, or external services. |

Bundles do not collect Kubernetes Secret objects, backups, or credential files. They do contain host names, IP addresses, VergeOS System names, and operational and audit log lines. Log lines are copied as written and are not redacted, so they can contain sensitive values. Treat bundles as sensitive, and review the archive before you share it outside your organization.

Limits: 32 MiB per file and 512 MiB of evidence in total; logs cover at most 24 hours and 5,000 lines per container.

## Before you begin

- Record the incident time and the installed VSM version. Collect promptly: Kubernetes keeps events for only about an hour.
- Choose protected storage for the archive.
- **Kubernetes only:** support bundles are off by default. Set `supportBundles.enabled=true` in your Helm values and run `helm upgrade`. Until you do, **Health & diagnostics** says that collection is disabled and names this setting. Your cluster must enforce NetworkPolicy to isolate the collector.

## Steps

1. Open **Settings > Health & diagnostics > Support bundles**.
2. Select **Create support bundle** and wait for collection to finish.
3. Download the archive. Web archives expire one hour after collection completes.
4. Open `manifest.json` at the root of the archive. Confirm the version and collection time match the incident. Review these lists:
   - `failed_collectors`, `absent_files`, `truncated_files`, and `skipped_for_size` mark evidence that is missing or cut. The page labels such a bundle **partial**. A partial bundle is still useful; tell support what is missing.
   - `tail_capped_logs` lists logs that reached the 5,000-line limit. `empty_files` lists evidence that had nothing to collect. Neither is a failure.
5. Share the reviewed archive through your approved support channel, with the symptom, the incident time, and what you already tried.

### Collect from the appliance console

If the web interface is unavailable on an appliance:

1. In the appliance console, choose **Support bundle**, or run `sudo vsm-tui --support-bundle` over SSH.
2. Wait for the archive path, `/tmp/vsm-support-<timestamp>.tar.gz`.
3. Copy the archive off the appliance, for example with `scp`, before a restart or cleanup removes it from `/tmp`.

Console collection needs 2 GiB free in the filesystem that holds `/tmp`, plus a 256 MiB reserve. If it reports a capacity error, remove old bundles or free space and try again. Collection and factory reset cannot run at the same time.

## Verify and clean up

- The archive opens and contains `manifest.json`.
- Keep copies access-controlled and delete them when the support case no longer needs them.

## If collection fails

| Symptom | What to do |
| --- | --- |
| The page says collection is disabled (Kubernetes) | Set `supportBundles.enabled=true` and upgrade the release. |
| Status is unavailable | The collector service is down. Restore it, then create a new bundle. Jobs that were running when it stopped do not resume. |
| Collection stops because storage is full | Wait for older archives to expire (one hour), then try again. On Kubernetes, have your cluster operator check the collector's ephemeral storage (limit 2 GiB). |
| Download returns 410 | The archive expired. Create a new bundle. |
| The API or database is down | The web workflow cannot run. On an appliance, use the console. On Kubernetes, follow your cluster's recovery procedures and collect logs with your own tools. |
