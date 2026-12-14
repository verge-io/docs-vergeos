---
title: "Triage Alerts"
description: "Work the Alerts queue: filter by urgency, state, posture, and System, and understand how Alerts relate to alarms and notifications."
semantic_keywords:
  - "VSM triage Alerts queue"
  - "VSM filter Alerts urgency state posture"
  - "VSM failed action alert retry"
  - "VSM Alerts alarms notifications difference"
use_cases:
  - triage_alerts
  - filter_alerts_queue
  - resolve_failed_action_alert
  - distinguish_alerts_alarms_notifications
tags:
  - vsm
  - alerts
  - alarms
  - notifications
  - triage
  - failed-actions
categories:
  - VSM
  - Operations
---

# Triage Alerts

Open **Operate > Alerts** for one queue of conditions that may need attention. Alerts combines alarms reported by VergeOS with VSM's own evaluations of protection, lifecycle, capacity, and data quality.

**Applies to:** Both

Filter by urgency, state, posture, System, or the shared fleet scope. Each row identifies the System, source condition, coverage, freshness, and current lifecycle state.

**Active impact**, **At risk**, and **Opportunity** remain distinct. An alarm whose condition VSM cannot classify displays **Needs assessment**; this does not imply an outage. Repeated instances share a condition row that can be expanded to inspect the affected Systems.

A practical alert workflow is:

1. Confirm fleet scope and source coverage.
2. Open the highest-urgency current alert.
3. Read the summary, affected resource, source evidence, freshness, and recommended next step.
4. Follow its deep link to the System, alarm, inventory object, protection relationship, lifecycle record, or capacity detail.
5. Correlate with metrics, logs, tasks, and recent actions.
6. If a change is justified, launch it from the native page and review the action preview.
7. Track completion under **Actions** and confirm the alert changes state after fresh evidence arrives.

Do not close or ignore an alert solely because its immediate symptom disappears. Confirm that the underlying evidence is fresh and that no policy or protection gap remains.

The Alerts list and an open alert refresh every 30 seconds while the page is active.

## Failed-action alerts after a retry

A failed VSM action raises an alert that names the affected System. When a later attempt of the same request succeeds, VSM resolves that alert automatically, and Alerts and Overview no longer show it. The retry counts as the same request only when it targets the same System, action, resource, and tenant with the same inputs. It must also be created after the failure finished.

The alert remains when:

- the later attempt is still pending, was canceled, or failed;
- the later attempt started before the failure finished;
- any input changed, such as a different snapshot name, target version, or credential purpose.

If a later attempt of the same request fails, the alert returns. Resolution changes only the alert. The failed action and its VergeOS task remain in **Actions**, **Tasks**, and **Audit**, and VSM never retries an action for you.

## Alarms and notifications

In **Operate > Alerts**, filter **Source** to **Alarm** for conditions synchronized from VergeOS. Open an alert and choose **View source alarms** for the underlying records, severity/status filters, occurrences, policy state, and delivery history. Existing alarm bookmarks continue to work.

Alarms and alerts are related but not identical. An alarm is source event evidence; an alert is VSM's normalized operational unit and may incorporate alarms, protection, lifecycle, capacity, or data-quality evidence.

The **Notifications** drawer (the bell) shows in-app messages produced by [Alert policies](../../automate-protect-and-extend/automation/alert-policies.md). Email, Slack, Microsoft Teams, and webhook delivery are separate [notification subscriptions](../../automate-protect-and-extend/automation/notifications.md) that a platform administrator configures. Do not assume an external message was sent unless your administrator has set up that channel.
