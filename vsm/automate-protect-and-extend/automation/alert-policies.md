---
title: "Set Alert policies"
description: "Suppress expected alarms, quiet them during maintenance, escalate persistent ones, and route them to the in-app Notifications inbox."
semantic_keywords:
  - "VSM Alert policy suppress VergeOS alarms"
  - "VSM maintenance window quiet alarms"
  - "VSM escalate persistent alarms"
  - "route alarms to VSM Notifications inbox"
use_cases:
  - suppress_expected_alarms
  - quiet_alarms_during_maintenance
  - escalate_persistent_alarms
  - route_alarms_to_inbox
tags:
  - vsm
  - alert-policies
  - alarms
  - alerts
  - maintenance
  - escalation
  - suppression
  - automation
categories:
  - VSM
  - Automation
---

# Set Alert policies

Alert policies control how VSM handles alarms that VergeOS Systems report. They keep expected ones out of the in-app inbox and quiet them during maintenance. They also raise urgency when alarms persist, and route them to the in-app **Notifications** inbox. Policies do not send email, Slack, or other external messages; to do that, [create a notification subscription](notifications.md).

{% hint style="warning" %}
Suppression and maintenance policies affect only the in-app **Notifications** inbox. Matching VergeOS alarms still appear in **Alerts**, and notification subscriptions still deliver them. One exception: an active maintenance policy that matches `telemetry_metrics_gap` hides the metrics-gap Alert for those Systems. During maintenance, disable or narrow the subscriptions you want to silence.
{% endhint %}

**Applies to:** Both

**Required role:** Platform administrator at global scope

## Policy kinds

| Kind | What it does |
| --- | --- |
| **Suppression** | Keeps matching alarms out of the in-app inbox, with a recorded reason |
| **Maintenance** | Keeps matching alarms out of the in-app inbox between a start and end time |
| **Escalation** | Raises the in-app urgency level after the alarm has been open for set numbers of minutes |
| **Route** | Sends matching events to the VSM **Notifications** inbox |

## Create a policy

1. Open **Settings > Alert policies**. The page heading is **Alarm policies**.
2. Select **New policy**.
3. Enter a **Name** and choose the **Kind**.
4. Narrow what the policy matches. Leave a field empty to match everything:
   - **Severities**, for example `critical,warning`;
   - **Alarm types** and **Resource kinds**, comma separated;
   - **System selector**: choose **System IDs**, **Group IDs**, or **Tag IDs**, then enter the IDs in **Selector IDs**. To find an ID, open the System and look under **Technical details > System ID**. System group and tag IDs are not shown in the interface: while signed in, open `https://<vsm-domain>/api/fleet-organization` and copy the `id` from the `groups` or `tags` list.
5. Complete the fields for the kind:
   - **Suppression**: a **Reason**.
   - **Maintenance**: a **Reason** and the **Maintenance window**.
   - **Escalation**: **Steps** as `minutes:level` pairs, for example `0:warning,30:urgent`.
6. Save the policy.

## Verify

Start with a narrow selector, such as one System. Confirm that a matching alarm is kept out of the inbox, escalated, or routed as expected before you widen the policy.

## Undo

Disable or delete the policy. Record an owner and reason for every suppression and maintenance policy, and remove them when they are no longer needed.
