---
title: "Troubleshoot common issues"
description: "Common symptoms when using VSM and what to do about each, plus checklists for starting a shift and ending an investigation."
semantic_keywords:
  - "VSM troubleshoot common issues"
  - "VSM shift start checklist"
  - "VSM end investigation checklist"
use_cases:
  - troubleshoot_common_issues
  - run_shift_start_checklist
  - close_out_investigation
tags:
  - vsm
  - troubleshooting
  - checklist
  - shift-start
  - investigation
categories:
  - VSM
  - Maintenance and Monitoring
---

# Troubleshoot common issues



**Applies to:** Both

| Symptom                                    | What to do                                                                                                           |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| No Systems visible                         | Reset fleet scope. If still empty, ask an administrator to verify your user/group binding.                           |
| Expected System missing from a page        | Check scope, page-specific filters, RBAC coverage count, and whether the System is disabled.                         |
| Data looks old                             | Read the timestamp and freshness state; inspect Tasks and VSM health or ask an administrator to validate the System. |
| Empty metrics chart                        | Expand the time range, verify resource filters and coverage, and check whether metrics onboarding completed.         |
| Metrics **Workloads** shows **Select a System** | Choose a System in the **System** list. The Workloads view loads data for one System at a time. |
| Failed-action alert still shown after a retry | Confirm the retry succeeded and used the same System, resource, and inputs. A changed input is a new request; review the original failure separately. |
| Table shows fewer rows than expected | Check the page's search box, filters, and sort. On pages such as Alerts, clear the search and each filter. On complete tables, such as those in Settings, select **Reset filters and sort**. |
| No recent logs                             | Verify time and System scope, then ask an administrator to check log coverage and syslog connectivity.               |
| License blocks an action | Give the failure code and action ID to a platform administrator. Continue monitoring; prepare a fresh action after licensing recovers. |
| Action button absent                       | Your role may be read-only, observability-only, or outside the resource scope.                                       |
| Confirmation rejected                      | Type the exact current phrase. If it expired or state drifted, prepare a fresh action.                               |
| Action appears stuck                       | Open its detail, correlate the VergeOS task, and give the action ID to an administrator. Do not submit duplicates.   |
| Assistant cannot answer                    | Verify agent availability, your scope, and the relevant source coverage; use the native page for the same evidence.  |
| A link shows fewer Systems for a colleague | Users see only their own permitted scope, even when the URL is identical.                                            |

## Shift-start checklist

- [ ] Confirm your identity and fleet scope.
- [ ] Check Overview coverage and stale-data banners.
- [ ] Review Service posture and ranked attention.
- [ ] Inspect new alerts with active impact or immediate urgency.
- [ ] Check failed or long-running Actions and Tasks.
- [ ] Review protection and lifecycle gaps relevant to scheduled work.
- [ ] Read handoff notes and recent Audit entries for active changes.

## Before ending an investigation

- [ ] Evidence is fresh enough for the conclusion.
- [ ] Scope and coverage are recorded.
- [ ] Affected System and resource IDs are captured.
- [ ] Relevant alert, alarm, task, and action IDs are correlated.
- [ ] Any action outcome was verified through new System evidence.
- [ ] Remaining risk and owner are recorded.
- [ ] No secrets were copied into tickets, chat, or screenshots.
