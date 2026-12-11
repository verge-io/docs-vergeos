---
title: "Check VSM health"
description: "Check the health of VSM's own components and data sources before you rely on what it reports about your Systems."
semantic_keywords:
  - "VSM health checks components"
  - "VSM data source health"
  - "VSM unhealthy component support"
use_cases:
  - check_vsm_health
  - diagnose_unhealthy_component
  - gather_support_information
tags:
  - vsm
  - health
  - diagnostics
  - components
  - data-sources
  - support
categories:
  - VSM
  - Maintenance and Monitoring
---

# Check VSM health

Check VSM's own components before you trust what it shows about your Systems. A healthy API with stale inventory or missing logs cannot support a reliable conclusion.

**Applies to:** Both

**Required role:** Any signed-in user can open **Health & diagnostics** and see source coverage for the Systems in their scope. VSM component status and support bundles require **Platform administrator** at global scope.

## Health checks

| Check | What it tells you |
| --- | --- |
| **Settings > Health & diagnostics** | Status of each VSM component, storage pressure, and per-System source coverage |
| `GET https://<vsm-domain>/health` | The VSM API process is running. Use it for an external uptime monitor. |
| `GET /api/health/vsm` (signed in) | Component-level status, the same data as the Settings page |
| `GET /ready` inside the cluster (Kubernetes) | The API is ready to serve. It is not published through the default Gateway. |

On Kubernetes, also check workloads and events:

```bash
kubectl -n vsm get pods,pvc,svc
kubectl -n vsm get events --sort-by=.lastTimestamp
```

On the appliance, **Health & diagnostics** also shows host storage, operating system update status, and whether a restart is required.

## When something is unhealthy

- If one System is affected, check its onboarding or synchronization status in **Manage > Systems**, and [diagnose metrics and logs](metrics-and-logs.md).
- If every System shows the same telemetry problem, the cause is likely VSM's own metrics or log store, not your Systems.
- [Collect a support bundle](support-bundles.md) before you restart components.

## Information to give support

Collect only what is needed, and keep secrets out:

- VSM version and deployment (appliance, or Kubernetes starter or scale profile);
- time range and time zone of the problem;
- affected System and action IDs;
- the failed onboarding gate or action stage;
- recent error messages, without credentials;
- whether DNS, TLS, firewall, identity provider, or System configuration changed recently;
- a reviewed [support bundle](support-bundles.md).
