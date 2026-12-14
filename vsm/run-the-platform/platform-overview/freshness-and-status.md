---
title: "Read freshness, coverage, and status"
description: "How VSM labels data freshness, source coverage, and status, and what each label means for the conclusions you draw."
semantic_keywords:
  - "VSM data freshness labels"
  - "VSM source coverage status"
  - "VSM status severity colors"
  - "VSM stale data indicator"
use_cases:
  - interpret_data_freshness
  - check_source_coverage
  - read_status_colors
  - judge_data_reliability
tags:
  - vsm
  - freshness
  - coverage
  - status
  - severity
  - stale-data
categories:
  - VSM
  - Platform Overview
---

# Read freshness, coverage, and status

VSM reads from its own inventory and telemetry stores. A page can load while one source is stale or unavailable, so freshness and coverage are part of every answer.

**Applies to:** Both

## Freshness

VSM labels ordinary inventory connection freshness as:

| State   |     Age of last successful contact | Interpretation                                                              |
| ------- | ---------------------------------: | --------------------------------------------------------------------------- |
| Fresh   |               Less than 15 minutes | Suitable for current operational use, subject to source-specific timestamps |
| Aging   |             15 to under 60 minutes | Use caution; verify before acting on fast-changing state                    |
| Stale   |                      1 to 24 hours | Do not treat as current without live validation                             |
| Unknown | No timestamp or more than 24 hours | VSM cannot make a current claim                                             |
| Syncing |   A synchronization is in progress | Wait for completion or inspect the related task                             |

Some telemetry and protection sources have source-specific windows. Always read the timestamp and banner presented on the page.

Coverage states answer a different question:

- **Fresh/Aging:** the source is configured and has recent enough evidence.
- **Stale/Unknown:** the source exists but cannot support a current conclusion.
- **Unconfigured/Not monitored:** no supported source is providing the evidence.
- **Scoped out/Partial:** your filters or RBAC scope exclude some contributors.

Missing evidence is never proof that a System is healthy, compliant, or protected.

## Status and severity colors

Status badges across the platform use the same color meanings in Light and Dark mode, including pages, workspaces, drawers, Settings and assistant results. Read the text with the color: severity describes a source condition, state describes assessed impact, and urgency tells you when to act.

| Color | States and meaning | Operator response |
| --- | --- | --- |
| **Red** | Critical source severity, Active impact, failed checks or connections, expired/invalid credentials, Immediate urgency | Investigate now. A failed connection or readiness check does not by itself establish a workload outage. |
| **Amber** | Warning, At risk, degraded, Soon urgency, expiring certificates, pending reboots, stale/aging evidence | Review the risk, verify evidence, and arrange the needed work. |
| **Green** | Confirmed Normal/Healthy, valid, ready, or passed; Fresh coverage | The specific check passed. A connected API or fresh source does not prove every workload is healthy. |
| **Blue** | Information, Opportunity, Planned urgency, or work in progress | Review context or track planned work; this is not an incident classification. |
| **Gray** | Unknown, Needs assessment, Not monitored, inactive, or no urgency | Obtain missing evidence when needed. Gray is not a healthy verdict. |

An Offline inventory badge can represent a stopped or hibernated VM, or a node that VergeOS reports stopped, offline, or unresponsive, and stays gray. The node's VergeOS status appears beside the badge. An Offline managed System reports failed connectivity and is red.

Every status retains its text label. Unknown and unmonitored states never turn green. Lifecycle summary cards show **Failure reported**, **Needs attention**, **Unknown coverage**, or **None reported** alongside the count. Zero reported issues is neutral because missing or truncated coverage may hide issues. Expired/invalid certificates make the corresponding expiry-window card red; future expiry is amber. Always check the card's scope and coverage.

Visible state labels explain the condition in the interface; this guide owns the color reference. Brand accents and colors distinguishing chart series do not express severity. Utilization bars use blue, including at 100%, until a separate assessment establishes an operational condition.

Across Tasks, Actions, activity workspaces and notifications, failed operations are red, confirmed successes green, and queued or running work blue. Amber "Pending confirmation" means the operator must act. Canceled tasks and expired approval requests are inactive (gray); expired credentials are failures (red).

Health and Telemetry sources use the same freshness colors: stale or aging is amber, while unknown, unconfigured and outside-scope evidence is gray. A cohort anomaly is amber and calls for investigation. Optimization direction and confidence are informational; their colors do not indicate a service outage.
