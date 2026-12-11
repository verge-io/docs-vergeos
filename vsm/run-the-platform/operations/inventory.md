---
title: "Search inventory and use VM consoles"
description: "Search the VergeOS resources VSM has synchronized from your Systems, and open a virtual machine console from Inventory."
semantic_keywords:
  - "VSM search inventory VergeOS resources"
  - "VSM open VM console"
  - "VSM virtual machine actions"
  - "VSM console already open another administrator"
use_cases:
  - search_inventory
  - open_vm_console
  - run_vm_power_action
  - reconnect_vm_console
tags:
  - vsm
  - inventory
  - virtual-machines
  - vm-console
  - search
  - vm-actions
categories:
  - VSM
  - Operations
---

# Search inventory and use VM consoles

Open **Operate > Inventory** to search the VergeOS resources VSM has synchronized from your Systems.

**Applies to:** Both

Use the text query, resource kind, System, and shared scope together. Common resource kinds include Systems, clusters, nodes, tenants, and virtual machines. Open a result to view its workspace, relationships, alerts, and available operations.

Inventory is a projection, not a live VergeOS browser. Check the **Updated** or freshness indicator before relying on power state, capacity, or relationship data. If a recently created or deleted object is missing, wait for sync or ask an administrator to inspect the System's synchronization health.

## Virtual-machine actions

Users with appropriate scope and role can launch supported VM power actions from the VM workspace. A **Tenant operator** is limited to VM actions; **Read only** and **Observability administrator** roles cannot create them.

VSM displays a preview and requires typed confirmation for a mutating action. Confirm the exact VM, System, requested state, and blast radius. After confirming, follow the action request rather than repeatedly submitting the same change.

## Open a VM console

Open a VM's console in your browser without signing in to VergeOS.

**Required role:** **Platform administrator**, **System administrator**, or **Tenant operator** with the VM's System, cluster, or tenant in scope. **Read only** and **Observability administrator** cannot open consoles.

### Steps

1. Open **Operate > Inventory** and select the VM.
2. In the VM workspace, select **Console**. The **Remote console** page shows the console type: `VNC`, `SPICE`, or `SERIAL`.
3. Select **Connect**. The status reads "`<type>` console connected."
4. If the status adds "Another administrator already has this console open.", someone else is using the console. Coordinate with them before you type.
5. Use the toolbar as needed:
   - **Send Ctrl+Alt+Del** (VNC and SPICE), after you confirm;
   - **Keyboard** (VNC) for **Tab**, **Esc**, **Windows**, and sticky **Ctrl**, **Alt**, and **Win** keys;
   - **Paste clipboard**, or **Manual paste** to type up to 1,024 characters into a masked field and select **Paste in console**;
   - **Copy**, **Fit to window** or **Actual size** (VNC), and **Fullscreen**.
6. Select **Disconnect** when you finish.

Opening, closing, and each paste are recorded in **Audit**. VSM records the number of pasted characters, never the text.

### Limits and reconnecting

- A console session lasts at most 30 minutes. VSM rechecks your access every 30 seconds and closes the session if your access is removed.
- If the session ends or disconnects, select **Retry** to start a new one.
- "VM console access is not permitted on this System" means your role does not allow consoles on that System.
- "Administrative credential unavailable" means VSM has no working administrative key for the System. Ask a platform administrator to [recover it](../system-administration/manage-systems.md#recover-the-administrative-key).
- If the browser denies clipboard access, use **Manual paste**.

The console runs through the VSM web address over HTTPS and WebSocket. No other ports are needed from your browser.
