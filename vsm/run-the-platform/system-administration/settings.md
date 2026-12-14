---
title: "Settings and runtime configuration"
description: "How to open and search Settings in VSM, and which settings change at runtime."
semantic_keywords:
  - "VSM Settings pages search"
  - "VSM runtime settings source precedence"
  - "settings restart pending VSM"
  - "System Snapshot VM coverage discovery"
use_cases:
  - open_vsm_settings
  - find_setting_by_keyword
  - review_runtime_setting_source
  - apply_setting_requiring_restart
  - enable_system_snapshot_discovery
tags:
  - vsm
  - settings
  - runtime-configuration
  - helm
  - dark-mode
  - system-snapshots
categories:
  - VSM
  - System Administration
---

# Settings and runtime configuration

Open your account menu at the bottom left and choose **Settings**. On a narrow screen, the account menu is in the navigation drawer. Settings opens over your workspace; closing it returns you to the same System scope and filters.

Search the Settings sidebar for a section or keyword, such as "SSO", "SMTP", or "API key". A lock marks pages that need a platform administrator. Each form keeps its own **Save**, **Test**, and confirmation steps, and VSM asks before you leave unsaved changes.

To switch between light and dark mode, open the account menu and choose **Switch to dark mode** or **Switch to light mode**.

**Applies to:** Both

**Required role:** Platform administrator at global scope for most pages. **Roles & organization**, **Metrics & logs**, and **Health & diagnostics** are readable within your scope. **About & open-source software** is available to everyone.

## Settings pages

| Group | Page | Use it to |
| --- | --- | --- |
| Access & security | **Sign-in & account** | Configure [single sign-on](../authentication/single-sign-on.md) and change the `vsmadmin` password |
| | **Roles & organization** | Manage System groups, tags, and [access bindings](../authentication/access.md) |
| | **Sessions & limits** | Set session length and sign-in and API rate limits |
| | **Service accounts** | Create [read-only API identities](../../automate-protect-and-extend/integrations-and-apis/service-accounts.md) |
| Connections | **AI provider** | [Choose the assistant's provider and model](../../automate-protect-and-extend/private-ai/ai-provider.md) |
| | **Assistant behavior** | Set assistant budgets and timeouts |
| | **Credentials** | Review [credential expiry](manage-systems.md#review-credential-expiry) across Systems |
| | **Notifications** | Deliver events by [webhook, Slack, Microsoft Teams, or email](../../automate-protect-and-extend/automation/notifications.md) |
| | **Alert policies** | [Suppress, schedule, escalate, or route](../../automate-protect-and-extend/automation/alert-policies.md) Alerts |
| Data & collection | **Metrics & logs** | Check [telemetry sources and exporters](../maintenance-and-monitoring/metrics-and-logs.md) |
| | **Retention & explorer links** | Set [metric history](../maintenance-and-monitoring/metric-history.md) and explorer links |
| | **Onboarding & syslog** | Set exporter image settings and the advertised syslog host and port |
| VSM | **General & advanced** | Review every runtime setting, the setup checklist, and advanced values |
| | **Identity & certificates** | Change the VSM DNS name and certificates ([appliance](../appliance/identity-and-certificates.md); on Kubernetes, see [Identity and certificate management](../../plan-and-deploy/implementation-guide/kubernetes.md#identity-and-certificate-management)) |
| | **Outbound proxy** | Configure the proxy (appliance) or view it (Kubernetes) |
| | **Updates** | [Update the appliance](../appliance/updates.md) (appliance only) |
| | **License** | [Manage the VSM license](license.md) |
| | **Health & diagnostics** | Check [VSM health](../maintenance-and-monitoring/health.md) and [collect support bundles](../maintenance-and-monitoring/support-bundles.md) |
| | **About & open-source software** | See the version and third-party notices |

## How runtime settings work

Runtime settings are typed values stored in the VSM database. For each setting, VSM uses the first value it finds:

1. a value saved in Settings;
2. a value from the deployment (Helm values or the environment);
3. the built-in default.

**General & advanced** shows each setting's effective value and its source (`db`, `helm`, `env`, or `default`). It also shows when the setting takes effect, who last changed it, and whether a restart is pending. A value saved in Settings keeps winning after a Helm upgrade.

| Area | Examples | Takes effect |
| --- | --- | --- |
| Sign-in and API | Sign-in, API, and token rate limits; maximum session length | Immediately |
| Explorer links | Metrics Explorer and Logs Explorer URLs | Immediately |
| Onboarding | Exporter image pull Secrets, advertised syslog host and port | For the next onboarding or reconfiguration. Systems already forwarding logs keep their current destination. |
| Exporter image | Image for new exporters | Next exporter install or reconcile |
| Assistant budgets | Turn and tool budgets, token budgets, turns per conversation, provider timeout | Immediately |
| Worker scheduling | Schedule reconciliation interval | At the worker's next scheduling pass |
| Protection | Automatic System Snapshot discovery | Immediately |
| AI provider | Provider, model, endpoint, authentication | New chat turns |
| Assistant process | Concurrency, mutating-tool gate | After the assistant service restarts |
| Advanced | Telemetry metric registry, API log level | After the API restarts |

When a setting needs a restart, restart the service VSM names and check that the pending flag clears. On Kubernetes, use `kubectl rollout restart` on that Deployment.

Some values belong to the deployment and are not editable here. These are the database, cache, and Temporal endpoints, listener ports, public origin, and trusted proxies. They also include installation identity, credential master keys, assistant envelope keys, and build metadata. Provider API keys and the single sign-on client secret are write-only and never shown.

## Automatic System Snapshot discovery

**Settings > General & advanced > Discover System Snapshot VM coverage** is off by default.

- **Off:** VSM still reports VM membership that already exists on a System, for example after someone browses snapshot contents in VergeOS. Without that evidence, a VM's System Snapshot coverage shows **Unknown**, not unprotected.
- **On:** for each System, VSM selects the latest full System Snapshot. If no VM membership exists for it, VSM asks the System to catalog the VMs in that snapshot, once per snapshot, using VSM's administrative credential.

Each catalog run on a System creates a temporary database from the snapshot while it scans. The run holds the snapshot recovery lock, so a restore on that System can wait behind it. Runs happen whenever a new snapshot is selected, at any hour, on every managed System. A System that takes a full snapshot every hour is scanned every hour. In VergeOS, the activity appears as the VSM administrative user finding objects in a System Snapshot.

Turn it on only if you want VM-level coverage evidence and your Systems can absorb the load. Turning it off applies to new snapshots immediately; a run already started finishes, and collected membership is kept.
