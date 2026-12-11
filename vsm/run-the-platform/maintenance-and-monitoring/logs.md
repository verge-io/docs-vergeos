---
title: "Search logs"
description: "Search the syslog events your Systems forward to VSM by System, time range, text, and field filters."
semantic_keywords:
  - "VSM search syslog events"
  - "VSM log search filters System time range"
  - "VSM investigate event sequence"
use_cases:
  - search_system_logs
  - filter_logs_by_field
  - investigate_event_sequence
tags:
  - vsm
  - logs
  - syslog
  - victorialogs
  - search
  - troubleshooting
categories:
  - VSM
  - Maintenance and Monitoring
---

# Search logs

Open **Operate > Logs** to search the syslog events your Systems forward to VSM. The page follows the shared fleet scope; narrow by System and time before you add text or field filters.

**Applies to:** Both

## Search controls

- **Contains** performs a case-insensitive literal message search. Leave the query blank to show all events. **LogsQL** accepts advanced filter expressions only; the page supplies grouping and counting.
- The time list offers windows from **Last 15 minutes** to **Last 30 days**, or **Custom range** for an increasing UTC range of at most 31 days.
- **Investigation recipes** apply prepared filters, such as **VM lifecycle**, **Storage transitions**, **Volume replication**, and **Email delivery failures**. A recipe shown as pending source validation is unavailable.
- **All severities** and the **Field counts · full range** panel narrow results by System, host, service, or severity. Each active filter appears as a removable tag; select a value to include it or use its exclude control.
- An optional refresh interval pauses while the browser tab is hidden or while you inspect an event.

The timeline above the results counts matching events over the whole range. Select a bar to zoom to that interval, and **Reset zoom** to return. **Events** lists individual events, capped at 1,000 per search; narrow the range or filters when the cap is reached. **Patterns** groups similar messages with their event, System, and host counts and first and last occurrence. **Export JSON · up to 1,000** downloads up to 1,000 events from the current search as a JSON file. Treat the file as operational evidence: it can contain host names, addresses, and message text.

Select an event to open **Event details**:

- **Original event** shows the unmodified message and parsed syslog fields.
- **Recognized context** explains a recognized VergeOS event shape. It is an interpretation, not a separate source of truth.
- **Related evidence** links to the matching inventory object when exactly one recent permitted object matches, and to System inventory, Metrics, Alerts, and Actions.
- **Surrounding events** shows up to 200 events from the same System and host within ±30 seconds; switch to ±2 minutes when needed. Message, service, and severity filters are relaxed for this view.

## Investigate an event sequence

1. Start with the affected System and a narrow time window.
2. Use the timeline to find the burst, then search the application name, hostname, severity, or message term.
3. Open the relevant event and review its surrounding events.
4. Correlate with the action request or VergeOS task that occurred at the same time.

VSM uses stable System identity to scope streams. An IP address, VM ID, or task ID is searchable content, not necessarily an indexed label. No matching logs does not prove that forwarding is healthy. If recent logs are missing, verify coverage and ask an administrator to check the System's remote syslog configuration and TCP path.
