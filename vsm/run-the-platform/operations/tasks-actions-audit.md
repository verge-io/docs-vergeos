---
title: "Tasks, Actions, and Audit"
description: "What the Tasks, Actions, and Audit pages each record, and which one to use to trace a change or an activity."
semantic_keywords:
  - "VSM Tasks Actions Audit difference"
  - "VSM typed confirmation action"
  - "VSM bulk action retry target"
  - "VSM trace a change audit log"
use_cases:
  - trace_a_change
  - confirm_mutating_action
  - follow_bulk_action
  - retry_bulk_target
  - review_audit_log
tags:
  - vsm
  - tasks
  - actions
  - audit
  - bulk-actions
  - typed-confirmation
categories:
  - VSM
  - Operations
---

# Tasks, Actions, and Audit

Three pages record activity. Each answers a different question.

**Applies to:** Both

These pages answer different questions:

| Page    | Question it answers                                                   |
| ------- | --------------------------------------------------------------------- |
| Tasks   | What work did a VergeOS System report?                                |
| Actions | What did a VSM user or agent request, confirm, and execute?           |
| Audit   | Who did what through VSM, against which scope, and with what outcome? |

## Tasks

Open **Operate > Tasks** to inspect synchronized VergeOS work. A task can exist without a VSM action, for example when someone made a change directly in VergeOS. Use the System and task identifiers to correlate it with logs and inventory changes.

## Actions

Open **Operate > Actions** to see VSM workflow requests and outcomes.

Action states include confirmation waiting, pending, running, succeeded, failed, canceled, and expired. Open an action to inspect the request, confirmation, workflow progress, failure details, and audit context.

If confirmation expires, prepare a fresh action so the preview reflects current state. If an action is running, do not submit duplicates; inspect its workflow and System task evidence first.

## Typed confirmation

Mutating actions require you to type the exact confirmation phrase shown on the card. The confirmation is bound to one action request and expires. This prevents a generic “yes” from approving a different or changed operation.

Before confirming:

- verify System and resource identity;
- read the exact proposed changes;
- check prerequisites and expected disruption;
- check whether the preview reports drift or a conflict;
- confirm the rollback or recovery path;
- ensure the action is inside your change window.

## Audit

Open **Protect > Audit** for the append-only VSM record. Filter to the relevant time, subject, System, or operation. Audit entries do not contain raw credentials. Use IDs to correlate an entry with Actions, Tasks, and support evidence.

## Bulk actions

A bulk action runs one action on each of several Systems. Each target action is recorded separately.

### Follow a bulk action to each System

A bulk action runs one action per target System. Each target action is recorded separately, so you can return to it after the launch dialog closes or the page reloads.

**Applies to:** Both

**Required role:** the bulk action's creator or a platform administrator to open the bulk action. Any role that can read actions on a System can open that System's target action.

- Open the bulk action from **Actions**. Its **Targets** section lists one row per target action you can read, in the order the bulk action listed them, with the System name, its outcome (for example **Failed** or **Skipped: site_offline**), and a **Details** link. A target VSM never dispatched shows **Skipped** with the health-gate reason. If your scope no longer covers some targets, the section says how many it is not showing.
- A target action shows its **Bulk action** row. Select **Open bulk action** to return to the bulk action. When you cannot read the bulk action, the row shows its short ID instead of a link.
- A target action that ran links to **System logs** for the time it ran and to all of its **Audit** entries, including ones VSM recorded on its own.
- On **Tasks**, the **Bulk action** column marks target actions and links to the bulk action when you can read it. Platform administrators also see the bulk action itself as **Bulk parent**, with **Fleet** as its System.

### Retry one bulk target

When a target of a finished bulk action failed, you can run that target again without rerunning the others.

**Applies to:** Both

**Required role:** a role that can run System actions on that System. You do not need to be able to open the bulk action.

- Select **Retry this target** on the failed row of the bulk action's **Targets** section, or under **Attempts** on the target action itself.
- The retry repeats the failed attempt's operation and options. For an update apply, the mode and maintenance window stay the same and you acknowledge the current readiness checks again. If the window has passed, select **Start now**. To change the operation, start a separate action from the System instead.
- Review the preview and confirm as usual. The retry becomes another attempt of the same target; earlier attempts show **Retried** and link to the latest one.
- When the bulk run stopped while a target was running, check the System first: VergeOS may have finished or partly applied the operation.
- **Retry this target** is not offered while the bulk action runs, while another attempt for that target awaits confirmation or runs, or after the target succeeded. A canceled or expired retry can be retried again.

Each failed attempt alerts on its own, so a target retried twice without success shows three alerts. A retry that succeeds clears all of that target's attempt alerts. The bulk action's alert clears once every target has an outcome that explains it. Earlier attempts, their audit entries, and the bulk action's own result stay unchanged.

### Understand bulk action alerts

A bulk request keeps its historical result in Actions and Tasks. Alerts and Overview show current attention: once every target has an explanatory terminal outcome, the failed parent no longer adds another alert. Failed targets alert individually, with links to the target attempt and the bulk request. Parent access remains limited to its creator and platform administrators.

A target with no outcome, or a target that failed and did not recover, keeps the bulk action's alert visible. Skipped or canceled work does not prove that a failed operation recovered. A later completed success for the same target and operation clears its failure attention. For attempts under the same bulk request, changed update-readiness acknowledgements do not prevent recovery; other operation inputs must still match. Original statuses and audit records remain unchanged.

If an action stays **Running** for a long time, see [Recover an action whose workflow stopped](../system-administration/manage-systems.md#recover-an-action-whose-workflow-stopped).
