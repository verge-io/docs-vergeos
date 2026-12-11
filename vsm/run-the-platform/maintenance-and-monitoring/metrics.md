---
title: "Investigate performance"
description: "Use the Metrics page to compare Systems across the fleet and investigate time-series performance data."
semantic_keywords:
  - "VSM Metrics page compare Systems"
  - "VSM time series performance"
  - "VSM offline node metrics"
use_cases:
  - compare_system_performance
  - investigate_performance_trends
  - interpret_offline_node_readings
tags:
  - vsm
  - metrics
  - performance
  - time-series
  - victoriametrics
  - trends
categories:
  - VSM
  - Maintenance and Monitoring
---

# Investigate performance

Open **Operate > Metrics** for time-series metrics from your Systems.

**Applies to:** Both

The page has three views:

- **Fleet** compares Systems inside the current fleet scope. Select **Explore data** to choose a metric and resource filters directly.
- **System** shows node and resource performance for the System you choose.
- **Workloads** shows workload performance for one System. Select a System in the **System** list first; the view loads no workload data until you do. Changing or clearing the System clears the selected workload.

1. Set the fleet and time scope.
2. Choose a view, System, metric, and relevant resource filters.
3. Look for when the change began, whether it is isolated, and whether the evidence is fresh.
4. Correlate the same time range with Logs, Alarms, Tasks, and Actions.

Charts can be empty because there was no activity, the exporter was not configured, the selected scope contains no matching resources, or telemetry is stale. Read the page's coverage state before interpreting an empty chart as zero.

VergeOS can keep reporting a node's last readings after the node stops. When inventory reports a node stopped, offline, or unresponsive, VSM marks it **Offline** and shows its current readings and drives as **Unavailable**. VSM also leaves the node out of current System, fleet, and Overview values. The coverage line says how many stopped nodes are left out.

Trends keep the node's last-known readings. The System and Fleet trend readouts are labeled **Last recorded**, and a stopped node's own trends are labeled **Last known**. If the stop was first observed after the selected period ended, that period keeps its readings.

How much history is available depends on the [metric history setting](metric-history.md).
