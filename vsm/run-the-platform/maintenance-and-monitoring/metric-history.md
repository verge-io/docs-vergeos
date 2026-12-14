---
title: "Metric history"
description: "Choose how many days of full-detail metric history VSM keeps, and see how older metrics are summarized over time."
semantic_keywords:
  - "VSM metric history retention days"
  - "VSM metrics summary archives"
  - "VSM VictoriaMetrics storage"
use_cases:
  - set_metric_retention
  - understand_metric_downsampling
  - plan_metrics_storage
tags:
  - vsm
  - metrics
  - retention
  - victoriametrics
  - storage
  - history
categories:
  - VSM
  - Maintenance and Monitoring
---

# Metric history

**Applies to:** Both

**Required role:** Platform administrator at global scope

In **Settings > Retention & explorer links**, a platform administrator selects **Full-detail metric history: 14 (default), 32, or 93 days**. The choice applies to all Systems and metric sources. There are no System policy bindings.

| Age | Available detail |
| --- | --- |
| Within the selected raw window | 60-second samples |
| After that window through 93 days | Five-minute summaries |
| 93–365 days | Hourly summaries |
| 365–1,095 days | Daily summaries |

These are total ages. Archive production starts when this deployment starts; a configured three-year limit does not mean three years of samples exist. The Metrics explorer and resource charts offer windows through 1,095 days. The API and `get_metric_range` report source segments and their resolutions. Archive coverage points are fractions of the expected minute samples.

Missing buckets stay missing; partial buckets are identified. Gauge means are weighted by actual sample counts, and throughput divides reset-aware counter increases by the observed time span. A single counter sample cannot establish a rate.

Maximum presentations read the retained bucket peak. Average presentations divide the summed observations by their summed sample counts across contributors. Neither archive means nor daily peaks reconstruct raw percentiles.

Changes are audited. Allow about two minutes for a change to take effect. On Kubernetes, the Helm or environment value `VSM_METRIC_HISTORY_DAYS` sets the starting value until an administrator saves one in Settings.

Increasing the raw window accumulates more detail going forward. It cannot recover expired samples. Available archives remain visible while the longer raw copies fill; full-detail points replace their archive fallback on a shared evaluation grid. Source resolutions and coverage describe the points actually returned. At a tier transition, the bucket ending at the boundary belongs to the older tier. Shortening restricts raw product reads; archived

## Storage

VSM keeps metrics in six VictoriaMetrics stores. There are three full-detail copies (14, 32, and 93 days). There are also three summary archives (five-minute for 93 days, hourly for 365 days, daily for 1,095 days).

The 14-day copy always receives metrics. Choosing 32 days adds the 32-day copy; choosing 93 days adds both longer copies. Longer full-detail history therefore uses roughly 1x, 3.3x, or 10x the full-detail storage of the 14-day choice, plus the archives. Size storage before you lengthen history.

Summaries are calculated directly from full-detail samples, so they never average earlier averages. If summary production stops, the missing intervals stay missing once the full-detail samples have expired.

