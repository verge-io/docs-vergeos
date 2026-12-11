---
title: "Configure an outbound proxy"
description: "Route the appliance's outbound internet traffic through an HTTP proxy when it has no direct internet access."
semantic_keywords:
  - "VSM appliance outbound HTTP proxy"
  - "VSM proxy direct destinations"
  - "appliance no direct internet access proxy"
use_cases:
  - configure_outbound_proxy
  - set_proxy_authentication
  - exclude_direct_destinations
  - disable_outbound_proxy
tags:
  - vsm
  - appliance
  - proxy
  - networking
  - outbound
categories:
  - VSM
  - Appliance
---

# Configure an outbound proxy

Route VSM's outbound internet traffic through an HTTP proxy when the appliance has no direct internet access.

**Applies to:** Appliance

**Required role:** Platform administrator at global scope

## Before you begin

- The proxy must be an HTTP proxy that supports `CONNECT` for HTTPS destinations. `https://` proxy URLs and SOCKS proxies are not supported.
- Allow the proxy to reach the destinations listed in [Network access](../../plan-and-deploy/implementation-guide/appliance.md#network-access).
- If the proxy inspects TLS, first [trust its issuing CA](identity-and-certificates.md#trust-a-private-ca-for-outbound-connections).
- Plan a short interruption. Applying a proxy change restarts k3s, which interrupts the appliance control plane and can briefly disrupt VSM.

## Steps

1. Open **Settings > Outbound proxy**.
2. Turn on **Enable outbound proxy** and enter the **HTTP proxy URL**, for example `http://proxy.example.com:3128`.
3. Expand **Advanced**. Under **Services using the proxy**, select each VSM service that needs the proxy: **Sign-in**, **AI providers**, and **HTTP delivery**. Optionally, set a separate **HTTPS destinations proxy URL**. Optionally, list **Direct destinations**, one DNS host or suffix per line. IP addresses and CIDR ranges are not accepted.
4. Under **Proxy authentication**, choose **Set credentials** and enter the username and password, or choose **No authentication**. When credentials are already saved, **Keep saved credentials** keeps them; the password is never shown again.
5. Select **Review changes**, review the proposed proxy settings and service restarts, select the acknowledgment check box, and select **Apply changes**.
6. Wait while the page reports that the appliance is restarting and reconnecting. Do not submit the change again.

Host package updates and VSM update discovery and downloads use this proxy whenever it is enabled, regardless of the selected services. The **Direct destinations** list applies to VSM application traffic only, not to host updates. Connections to managed VergeOS Systems, exporters, and SMTP stay direct.

## Verify

- **Effective proxy configuration** shows **Proxy enabled**, the expected endpoints, services, and direct destinations, and the page shows **Configuration: applied**.
- The status reports configured routing only. Confirm connectivity with real requests: **Check for updates** in **Settings > Updates**, an AI provider connection test, or an OIDC sign-in test.

## Undo or recover

- To return to direct connections, turn off **Enable outbound proxy** and apply the change. This also removes saved proxy credentials.
- If another administrator changed the configuration, select **Reload form** before you edit.
- If the web interface is unavailable, use **Identity, TLS and proxy > Remove outbound proxy** in the appliance console. It shows the removal and requires confirmation.

Appliance backups include the saved proxy credentials. A factory reset keeps the proxy configuration.

