---
title: "Send notifications"
description: "Deliver VSM events to people and tools outside VSM by webhook, Slack, Microsoft Teams, or email subscriptions."
semantic_keywords:
  - "VSM notification subscription webhook Slack Teams email"
  - "VSM SMTP relay email notifications"
  - "VSM notification digest delivery mode"
  - "VSM webhook receiver delivery failures"
use_cases:
  - configure_smtp_relay
  - create_notification_subscription
  - send_alerts_to_slack
  - receive_vsm_webhooks
  - troubleshoot_notification_delivery
tags:
  - vsm
  - notifications
  - webhooks
  - slack
  - microsoft-teams
  - email
  - smtp
  - automation
categories:
  - VSM
  - Automation
---

# Send notifications

Deliver VSM events to people and tools outside VSM by webhook, Slack, Microsoft Teams, or email. Each **subscription** sends chosen events from a chosen scope to one channel.

VSM has two other places that show notifications; neither of them is configured here:

- the **Notifications** inbox (`/notifications`) and the notifications drawer in the app, which show in-app messages to signed-in users;
- [Alert policies](alert-policies.md), which suppress, schedule, escalate, and route events to that in-app inbox.

**Applies to:** Both

**Required role:** Platform administrator at global scope

## Before you begin

- VSM must reach the destination over HTTPS (webhook, Slack, Teams) or reach your SMTP relay (email). Webhook, Slack, and Teams traffic can use the [outbound proxy](../../run-the-platform/appliance/outbound-proxy.md); SMTP always connects directly.
- For Slack or Teams, create an incoming webhook in that product and copy its URL.

## Configure email (SMTP relay)

Email subscriptions need an SMTP relay.

1. Open **Settings > Notifications** and find **SMTP relay**.
2. Turn on **SMTP enabled** and enter **Host**, **Port**, and **Security** (**Implicit TLS** or **STARTTLS**).
3. If the relay needs authentication, enter **Username** and **Password**. The password is stored encrypted and not shown again; to change it later, use **Replace password**.
4. Enter **From address** and, optionally, **From name**.
5. Enter **Public VSM URL**, for example `https://vsm.example.com`, so links in messages open VSM.
6. Select **Save SMTP settings**.

## Create a subscription

1. Open **Settings > Notifications** and select **New subscription**.
2. Enter a **Name**, for example `NOC operations`.
3. Choose a **Channel**: **Webhook**, **Slack**, **Microsoft Teams**, or **Email**. You cannot change the channel later.
4. Enter the destination:
   - **Slack webhook URL** or **Microsoft Teams webhook URL**: the incoming webhook URL. It is stored as a secret and not shown again.
   - **Recipient**: an email address.
   - **Webhook URL**: your receiver's HTTPS endpoint.
5. For Slack, Teams, and email, choose a **Delivery mode**: **Immediate** or **Digest**. For **Digest**, set the **Digest interval** to 5, 15, 30, or 60 minutes.
6. Choose **Event types**: **Alarm raised**, **Alarm escalated**, **Alarm cleared**, and **Action completed**.
7. Choose a **Severity floor**: events below it are not sent.
8. Choose a **Scope**: **Global**, **System group**, or **System**. For a group or System, enter its ID. To find an ID, open the System and look under **Technical details > System ID**. The interface does not show System group IDs. To find one, sign in and open `https://<vsm-domain>/api/fleet-organization`. Copy the `id` from the `groups` list.
9. Select **Create subscription**. For a webhook, VSM shows the signing secret once; copy it now (see below).

## Verify

1. On the subscription, select **Send test**. VSM queues a test event and sends it within moments.
2. Confirm the message arrives.
3. Open the subscription's deliveries to see each attempt, its status, and any error.

## Webhook receivers

A webhook receiver gets JSON with three headers: `X-VSM-Event-Id`, `X-VSM-Timestamp`, and `X-VSM-Signature`.

- **Verify the signature.** `X-VSM-Signature` is the lowercase hexadecimal HMAC-SHA256 of `<timestamp>.<raw request body>`, keyed with the subscription's signing secret. Compare with a constant-time comparison, and reject requests that do not match.
- **Check freshness.** Reject requests whose `X-VSM-Timestamp` (Unix seconds) is far from your clock, for example more than five minutes, to limit replays.
- **Deduplicate** by the `event_id` field in the verified body. It matches `X-VSM-Event-Id`, but the signature covers only the timestamp and body, not that header. Retries can deliver the same event twice.
- **Respond with 2xx** only after you accept the event. VSM retries timeouts, network errors, and HTTP 408, 429, and 5xx responses. Other 4xx responses are final.

Store the signing secret in the receiver's secret store, not in a ticket or source file. **Regenerate secret** replaces it; the old secret stops working immediately.

## When delivery fails

- A destination that keeps failing is paused automatically, and its failed deliveries are kept.
- After you fix the destination, open its deliveries and select **Redrive** on a dead-lettered delivery to send it again.
- To stop a subscription, turn off **Enabled**. Deleting a subscription also deletes its delivery history.
