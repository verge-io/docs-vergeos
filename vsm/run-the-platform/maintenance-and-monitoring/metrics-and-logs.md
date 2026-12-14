---
title: "Diagnose metrics and logs"
description: "Confirm that each System's metrics and logs are arriving in VSM, and repair a telemetry source that has gone silent."
semantic_keywords:
  - "VSM metrics logs not arriving"
  - "VSM exporter out of date reconcile"
  - "VSM silent telemetry source"
  - "VSM remote syslog TCP 8094"
use_cases:
  - diagnose_silent_telemetry
  - update_outdated_exporters
  - reconcile_exporter
  - verify_log_forwarding
tags:
  - vsm
  - telemetry
  - metrics
  - logs
  - exporter
  - syslog
  - diagnostics
categories:
  - VSM
  - Maintenance and Monitoring
---

# Diagnose metrics and logs

Each System sends VSM two kinds of telemetry. A per-System **exporter** that VSM runs collects metrics from the System's API. The System forwards its **logs** to VSM by remote syslog on TCP 8094. Use **Settings > Metrics & logs** to see whether both are arriving and to repair a silent source.

**Applies to:** Both

**Required role:** Any role with the System in scope can view. **Re-verify now** requires **System administrator** on that System or **Platform administrator**. Repairs require **Platform administrator** at global scope.

## Read the status

**Settings > Metrics & logs** shows recorded evidence; opening it does not contact your Systems. Expand a System row to see its sample count, observation window, exporter, credential expiry, and syslog status.

| Status | Meaning |
| --- | --- |
| Fresh | Data arrived recently. |
| **Aging** | The newest metric sample is 15 to 60 minutes old, or every recent attempt to collect from the exporter failed (the exporter is not running, or VSM cannot reach it). |
| **Stale** | The newest metric sample is at least an hour old. |
| **Unknown** | VSM cannot decide, for example because its own metrics or log store did not answer, or because no log has ever arrived. |

Logs are event-driven. VergeOS does not send log events on a schedule, so a quiet System with no recent log is not by itself an outage.

The exporter column shows **Current**, **Outdated**, or **Unknown**. **Outdated** means the exporter runs a different image than the one configured. **Unknown** means it was installed before VSM recorded exporter images; reconcile it to record one.

## Diagnose a silent source

1. Open **Settings > Metrics & logs** and expand the System's row.
2. Select **Re-verify now**, and wait for the observation time to update. Re-verifying only reads; it never repairs anything.
3. Check the reason shown:
   - `telemetry_backend_unconfigured` or `telemetry_backend_query_failed`: VSM could not query its own metrics or log store. If every System shows this, the problem is in VSM, not your Systems. Check [VSM health](health.md) before you touch any exporter.
   - `exporter_credential_rejected`: the System rejected the metrics key, and VSM stopped the exporter. [Rotate the metrics key](../system-administration/manage-systems.md#rotate-a-credential).
   - `exporter_scrape_down`: VSM cannot collect from the exporter. Check that the exporter is running and reachable.
4. For logs, make sure the System can reach VSM on TCP 8094. Make sure its remote syslog still points to VSM.
5. If a repair is needed, use the row's **Reconcile exporter** or **Reconfigure syslog** action. Review the preview and confirm.
6. Select **Re-verify now** again. The incident is resolved when a fresh metric or log arrives after the repair.

If explorer links are configured in **Settings > Retention & explorer links**, the row also offers links to the metrics and log explorers. The links filter to that System.

## Update out-of-date exporters

After a VSM upgrade changes the default exporter image, existing exporters keep running their old image until VSM reinstalls them. VSM never does this automatically.

**Required role:** Platform administrator to reconcile

1. Open **Settings > Onboarding & syslog** and check **Exporter image**. If it is tagged **Changed in UI**, a saved value overrides the release default. Update it to the image for your VSM release. Otherwise, exporters keep using the saved image.
2. Open **Settings > Metrics & logs**. **N exporters out of date** counts Systems whose exporter runs a different image than the configured one. It also counts Systems whose image VSM has not recorded.
3. Select **Reconcile N exporters**. The preview lists each System and any it will skip, with the reason. A System is skipped if it is not healthy, has no exporter key, or rejects its metrics key. If the System rejects its metrics key, rotate that key instead.
4. Type the confirmation. VSM reconciles a few Systems at a time with each System's existing key. A System succeeds only after its exporter is ready and fresh metrics arrive. One failure does not stop the others.
5. Select **Open bulk action** to follow each System's result.

While a System's reconcile runs, rotation, certificate re-trust, and offboarding for that System wait.

To reconcile one System, or one the bulk run skipped or failed, open its row menu. Select **Reconcile exporter**, then **Rotate** on the **Metrics exporter** credential. If the preview lists only cleanup operations, confirm it, wait for it to succeed, then select **Rotate** again.

### Exporter fails after a VergeOS upgrade

An exporter that does not support the System's new VergeOS release restarts repeatedly after the upgrade. VSM 1.1.1 configures exporter 2.1.3 by default. Before you upgrade VergeOS on a System, check [Supported VergeOS versions](../../plan-and-deploy/implementation-guide/supported-versions.md). If you already upgraded, reconcile the System's exporter as above.

If an onboarding attempt was prepared before the exporter image changed, it still carries the old image. Cancel it, or let its confirmation expire, and start a new one. If it already failed at the **Metrics** gate, select **Retry failed stage**.
