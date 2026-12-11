---
title: "Start at Overview"
description: "Use Overview to start a shift, incident, or health review with fleet totals, posture, ranked attention, and per-System health."
semantic_keywords:
  - "VSM Overview page fleet totals"
  - "VSM Service Readiness Optimization posture"
  - "VSM ranked attention list"
  - "VSM average node CPU meaning"
use_cases:
  - start_shift_at_overview
  - review_fleet_posture
  - triage_ranked_attention
  - interpret_average_node_cpu
tags:
  - vsm
  - overview
  - posture
  - noc
  - fleet-health
  - ranked-attention
categories:
  - VSM
  - Platform Overview
---

# Start at Overview

Overview is the normal starting point for a shift, an incident, or a health review. It combines fleet totals, posture, ranked attention, and per-System health without inventing a single fleet score.

**Applies to:** Both

## Service, Readiness, and Optimization

- **Service** asks whether users or workloads are affected now. Active alarms, offline Systems, and broken protection can contribute.
- **Readiness** asks whether planned work or near-term conditions create risk, such as update blockers, lifecycle gaps, or insufficient evidence.
- **Optimization** identifies improvement opportunities such as reclaimable or oversized resources. These are not incidents by themselves.

Each category shows its dimensions on first load; contributors can be expanded. Open the linked alert or System rather than judging only from a count.

## Ranked attention

Each ranked attention entry shows its condition, source detail, affected System, state, urgency, and evidence freshness without opening the alert.

Ranked attention orders current alerts using urgency, impact, confidence, freshness, and coverage. It is a starting queue, not an automatic instruction to change a System. Confirm the affected resources, evidence, and blast radius before acting.

## Interpret average node CPU

**Average node CPU now** is whole-node CPU utilization averaged across the contributing nodes at the current displayed sample. Each node has equal weight, regardless of its core count. For example, 30% means the contributing nodes are using 30% CPU on average. It does not mean every node is at 30%, or that 70% of fleet CPU capacity is available for placement.

A low average can hide one busy node. Check **Hottest node**, coverage and sample timestamps, then follow **Fleet performance** and Performance alerts for the resource and evidence requiring attention. Physical memory instead uses summed RAM used divided by summed RAM capacity for paired contributing nodes.

A System above its previous-window CPU **p95** is above its own recent baseline. That count describes a change, not an outage or a universal health threshold. CPU utilization alone does not establish workload impact. VSM's existing Performance assessment uses paired node CPU and RAM observations over its assessment window; its result is shown separately from the fleet average.
