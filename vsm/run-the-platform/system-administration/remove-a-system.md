---
title: "Disable, offboard, or delete a System"
description: "Pause or end VSM's management of a System: what disable, offboard, and delete each do and how to recover from them."
semantic_keywords:
  - "VSM offboard VergeOS System"
  - "disable System in VSM"
  - "delete System and history VSM"
  - "VSM System permanently offline"
use_cases:
  - disable_system
  - offboard_system
  - offboard_offline_system
  - delete_system
tags:
  - vsm
  - offboarding
  - systems
  - disable
  - delete
  - vergeos
  - syslog
categories:
  - VSM
  - System Administration
---

# Disable, offboard, or delete a System

Use these operations to pause or end VSM's management of a System. All three are in the System workspace's **Credentials** section. For a disabled System, **Manage disabled System** opens the same section.

**Applies to:** Both

**Required role:** Platform administrator at global scope

| Operation | What it does | How to recover |
| --- | --- | --- |
| **Disable** | Pauses inventory synchronization and metric collection. Keeps keys, inventory, group memberships, and history. Remote syslog stays configured. | **Enable System** resumes synchronization if VSM's credentials still work. |
| **Offboard** | Removes VSM's exporter, VSM's users and their keys on the System, and VSM's stored keys, applies the log forwarding choice you make, and leaves the System disabled. Needs a customer Admin API key. | If it stops partway, the System shows **Needs attention**. Retry with a fresh Admin API key; finished cleanup is not repeated. |
| **Offboard** with **System is permanently offline** | For a System VSM can no longer reach or that no longer accepts VSM's keys. Removes only VSM's exporter, collection registration, and stored keys. VSM's users, their keys, and log forwarding stay on the System. | If the System comes back, remove those users and syslog settings in VergeOS yourself. |
| **Delete** | Removes a disabled, offboarded System and its VSM data. You choose whether its metrics and logs are deleted now or kept until they expire. | Permanent. Onboarding the System again creates a new System record. |

Use **Disable** for a reversible pause, such as maintenance or an investigation. Use **Offboard** only when management should end.

## Offboard a System

### Before you begin

- Confirm the exact System and its owner.
- Export any audit or operational evidence your policy requires.
- Check that no actions are running on the System.
- Create a temporary Admin API key in VergeOS, owned by a full System administrator (not needed for a permanently offline System).

### Steps

1. Open **Manage > Systems**, select the System, and open **Credentials**.
2. Select **Offboard System**.
3. Enter the Admin API key. If the System is unreachable or no longer accepts VSM's keys, turn on **System is permanently offline** instead. If VSM can still reach the System with its own key, it refuses the offline option. In that case, turn the option off and enter an Admin API key.
4. Choose what happens to log forwarding: stop forwarding (default), or restore the System's previous log settings.
5. Select **Review offboarding**. Review the preview, including anything that will stay on the System, and select **Confirm Offboard System**.
6. Follow the action until it completes.

VSM never revokes the Admin API key you supplied. Delete it in VergeOS when you are done.

If you close the review before confirming, the action is canceled. If you navigate away after confirming, the action keeps running; return to **Credentials** and choose **Resume confirmation** if prompted.

### Verify

- The System shows as disabled, and the offboarding action succeeded.
- On the System, VSM's `vsm-admin` and `vsm-ro` users are gone (unless you used the offline option), and log forwarding matches your choice.

## Delete a System

1. Offboard the System first.
2. In **Credentials**, select **Delete System**.
3. Choose whether to delete the System's metrics and log history now or keep it until it expires.
4. Type the System name and confirm.

Deletion removes the System's inventory, alarms, actions, configuration history, baseline assignments, credentials, onboarding evidence, group and tag memberships, and access bindings scoped to that System. Shared users, service accounts, roles, groups, tags, and baseline definitions stay. Notification subscriptions and Alert policies that applied only to this System are disabled. The audit log keeps the System's identifier, and a removal record keeps its name and your history choice.

Deleting history from an external VictoriaLogs installation requires its delete API to be enabled. If it is not, deletion fails and you can retry after enabling it.

If deletion is interrupted, check the removal status in the System workspace. **Needs attention** means nothing was deleted; retry from the workspace.

Deletion is not secure media erasure. Backups keep their own copies until they expire.
