---
title: "Use the appliance console"
description: "Use the appliance VM console for host controls and recovery when the VSM web interface is unavailable."
semantic_keywords:
  - "VSM appliance VM console menu"
  - "appliance console recovery web interface unavailable"
  - "VSM appliance host controls"
use_cases:
  - open_appliance_console
  - recover_when_web_interface_unavailable
  - use_console_host_controls
tags:
  - vsm
  - appliance
  - console
  - tui
  - recovery
categories:
  - VSM
  - Appliance
---

# Use the appliance console

Open the appliance VM console from your hypervisor when the web interface is unavailable or you need host controls. Console access gives full administrative control of the appliance, so restrict it to authorized operators.

**Applies to:** Appliance

**Required role:** Access to the appliance VM console in your hypervisor. The console opens without a sign-in.

## Console menu

| Menu | Use it to |
| --- | --- |
| **Status** | Review appliance readiness and the advertised VSM address. |
| **Network** | Review interfaces, addresses, routing, and DNS. To change the address, see [Change the appliance address](identity-and-certificates.md#change-the-appliance-address). |
| **Identity, TLS and proxy** | Review identity and trust settings, and recover when web Settings is unreachable. Make routine changes in web Settings: see [Manage appliance identity and certificates](identity-and-certificates.md) and [Configure an outbound proxy](outbound-proxy.md). |
| **Credentials** | Change the operating system `admin` password. The VSM `vsmadmin` password is separate. |
| **Services** | **View recent logs** for diagnosis. **Restart VSM stack** interrupts VSM; collect a support bundle first when you can. |
| **Application update** | Install a signed VSM update bundle. See [Update VSM on the appliance](updates.md#update-with-a-signed-bundle-disconnected-appliance). |
| **OS security updates** | Check or install Debian security updates, change the update mode, restart the appliance, and recover the operating system. See [Maintain the appliance operating system](os-maintenance.md). |
| **Support bundle** | Collect diagnostics even when the VSM API is down. See [Collect diagnostics for support](../maintenance-and-monitoring/support-bundles.md#collect-from-the-appliance-console). |
| **Factory reset** | Erase VSM and provision it again. Read [Factory reset](factory-reset.md) first. |
| **Drop to shell** | Open an administrative shell when support asks you to. Appliance management and updates can overwrite manual changes; use Settings and console menus for configuration. Shell sessions are logged. |
