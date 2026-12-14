---
title: "Troubleshoot the appliance"
description: "Symptoms and checks for appliance problems during first installation, on an installed appliance, and when disk space is low."
semantic_keywords:
  - "troubleshoot VSM appliance"
  - "VSM appliance first installation problems"
  - "VSM appliance low disk space"
  - "VSM unreachable appliance"
use_cases:
  - troubleshoot_first_installation
  - troubleshoot_installed_appliance
  - resolve_low_disk_space
  - collect_evidence_for_support
tags:
  - vsm
  - appliance
  - troubleshooting
  - disk-space
  - support-bundle
  - networking
categories:
  - VSM
  - Appliance
---

# Troubleshoot the appliance

**Applies to:** Appliance

**Required role:** Platform administrator at global scope for web diagnostics. Authorized console access for host diagnostics.

## First installation

| Symptom | What to check |
| --- | --- |
| No URL appears after ten minutes | Open console **Status**. Check CPU, memory, disk space, DHCP or static network settings, DNS, and time. |
| The browser cannot connect | Confirm the address shown on the console, routing, and that TCP 443 is open. |
| Certificate warning | Expected with the generated certificate. [Install a trusted certificate](identity-and-certificates.md#install-a-trusted-tls-certificate) before production use. |
| Sign-in goes to the wrong host or reports an address mismatch | Sign in at the address the sign-in page shows, then [change the hostname](identity-and-certificates.md#change-the-appliance-hostname). If the IP address changed, [change the appliance address](identity-and-certificates.md#change-the-appliance-address). Check DNS. |
| Settings shows **Configuration: recovery required** | In the console, use **Identity, TLS and proxy > Restore previous configuration**. Do not submit replacement changes. |
| VSM opens but a System cannot connect | Check appliance-to-System TCP 443, the System URL, and that the API key belongs to a full System administrator. |
| Inventory works but metrics or logs do not | Check System-to-appliance TCP 8094, the exporter status, the advertised address, and firewall rules. See [Diagnose metrics and logs](../maintenance-and-monitoring/metrics-and-logs.md). |
| Services stay unhealthy | Use console **Services > View recent logs** and [collect a support bundle](../maintenance-and-monitoring/support-bundles.md) before you restart anything. Then follow the next section. |

## An installed appliance

1. Record the symptom, the time and time zone, the installed VSM version, and recent changes. Record whether the problem affects browser access, the whole appliance, or one System. Keep credentials out of your notes.
2. If you can sign in, open **Settings > Health & diagnostics**. Review component health, storage pressure, and how recent the observations are. If only one System is affected, review its onboarding or synchronization status. Missing or stale data does not mean everything is healthy.
3. If VSM is unreachable, open console **Status** and **Network**. Compare the advertised address with the URL you are using, check DNS and routing, and check the [network requirements](../../plan-and-deploy/implementation-guide/appliance.md#network-access). After a recent address or certificate change, follow that change's recovery steps instead of submitting new changes.
4. Review console **Services > View recent logs**. If an update or restart is involved, check **OS security updates** and the application update result. Then follow [operating system recovery](os-maintenance.md#recover-from-a-failed-operating-system-update) or [update recovery](updates.md#undo-or-recover). Let recovery verification finish before you restart again.
5. [Collect a support bundle](../maintenance-and-monitoring/support-bundles.md) while the evidence is current. If the cause is still unclear, send it to support before you make changes in the shell or restart repeatedly.

After you fix the problem, verify browser sign-in, current component health, and that managed Systems synchronize and send metrics and logs. Factory reset is not a troubleshooting step.

## Low disk space

As free space approaches the reserve (10 percent of the disk), VictoriaMetrics and VictoriaLogs stop accepting new data. Below the reserve, backups and updates refuse to stage, but services keep running. Kubernetes starts evicting pods only below 5 GiB free. See [Grow appliance storage](storage.md).
