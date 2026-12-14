---
title: "Manage appliance identity and certificates"
description: "Set the name the appliance answers on, install a trusted TLS certificate, and manage the certificate authorities VSM trusts."
semantic_keywords:
  - "VSM appliance TLS certificate install"
  - "VSM appliance hostname change"
  - "trust private CA outbound connections VSM"
  - "change VSM appliance IP address"
use_cases:
  - install_trusted_tls_certificate
  - trust_private_ca
  - change_appliance_hostname
  - change_appliance_address
tags:
  - vsm
  - appliance
  - tls
  - certificates
  - ca-bundle
  - hostname
  - dns
  - networking
categories:
  - VSM
  - Appliance
---

# Manage appliance identity and certificates

Use **Settings > Identity & certificates** to set the name VSM answers on and the certificate browsers see. You also set the certificate authorities VSM trusts for its own outbound connections. The appliance console has recovery controls for when the web interface is unreachable.

## Install a trusted TLS certificate

The self-signed certificate is useful only for initial access. Replace it with a certificate your browsers trust.

**Applies to:** Appliance

**Required role:** Platform administrator at global scope

### Before you begin

- Create a DNS record for the appliance.
- Obtain a PEM certificate chain whose Subject Alternative Name contains that DNS name, and its matching private key. Each file must be smaller than 192 KiB.
- Keep console access available in case the new certificate makes the web address unusable.

### Steps

1. Open **Settings > Identity & certificates**. If you don't see this page, your role doesn't include platform administration.
2. If the appliance identity is not yet the certificate's DNS name, enter that name in **New fully qualified DNS name**. Change identity and certificate in the same request.
3. Under **HTTPS certificate (browser)**, set **Certificate change** to **Install customer certificate**, then upload **Certificate chain (PEM)** and **Private key (PEM)**.
4. Select **Review changes**. Wait for the appliance to validate the upload and show the proposed certificate, address, and services that restart.
5. Select the acknowledgment check box, then select **Apply changes**. The change runs on the appliance; the page reconnects while services restart. Do not submit the change again while it is applying. If you don't confirm within five minutes, prepare the change again.

### Verify

- The page shows **Configuration: applied**.
- **HTTPS certificate (browser)** shows the expected **Names**, **Issuer**, **Self-signed: No**, and the **SHA-256** fingerprint of your certificate.
- Reopen the VSM URL; the browser accepts the certificate without a warning.

### Undo or recover

- To return to an appliance-generated certificate, set **Certificate change** to **Generate self-signed certificate** and apply it.
- If a bad certificate makes the web address unusable, open the appliance console, choose **Identity, TLS and proxy > Regenerate self-signed certificate**, type `yes`, reconnect, and upload the intended certificate in Settings.
- If the page reports **Configuration: recovery required**, use **Identity, TLS and proxy > Restore previous configuration** in the console. Do not keep submitting replacement changes to clear the warning.

The private key is write-only. It is cleared from the form after submission and must not appear in screenshots, logs, or support bundles.

## Trust a private CA for outbound connections

Install an internal or TLS-inspection CA so VSM services can verify HTTPS endpoints such as an identity provider, AI provider, webhook receiver, or inspecting proxy. This trust does not change the certificate VSM presents to browsers.

**Applies to:** Appliance

**Required role:** Platform administrator at global scope

### Before you begin

- Prepare a PEM bundle that contains CA certificates only. Private keys are rejected.
- The bundle replaces all additional shared trust. Include every root that must remain trusted.

### Steps

1. Open **Settings > Identity & certificates**.
2. Under **Outbound trusted CAs (connections from VSM)**, set **Trust change** to **Install or replace CA bundle**. Upload **CA bundle (PEM)**.
3. Select **Review changes**. Review the proposed certificate authorities and the services that restart. Select the acknowledgment check box, and select **Apply changes**.

When an outbound proxy is enabled, a trust change also restarts k3s so that host clients reload trust. The control plane is interrupted briefly.

### Verify

- The page shows **Configuration: applied**, and **Outbound trusted CAs** lists each CA with its expiry and SHA-256 fingerprint.
- Repeat a real connection that depends on the CA, such as an AI provider connection test or an OIDC sign-in test.

### Undo or recover

- To rotate a CA, first install a bundle with the old and new roots, rotate the endpoints, then install a bundle without the old root.
- To remove all additional trust, choose **Remove additional shared trust** in Settings or in the console **Identity, TLS and proxy** menu. Public roots remain trusted.

Installing a CA only in the appliance host operating system does not configure the VSM service containers. Use this page.

## Change the appliance hostname

Use this procedure when VSM moves to a new DNS name.

**Applies to:** Appliance

**Required role:** Platform administrator at global scope

### Before you begin

- Create the new DNS record.
- If the appliance uses a customer certificate, obtain one that covers the new name. An appliance-generated certificate is regenerated automatically.
- Prepare to update any OIDC identity provider registration for the new redirect and logout URLs.

### Steps

1. Open **Settings > Identity & certificates**.
2. Enter the name in **New fully qualified DNS name**. If you use a customer certificate, also choose **Install customer certificate** and upload the matching files.
3. Select **Review changes**. Review the new address and the suggested OIDC redirect and logout URLs. Select the acknowledgment check box, and select **Apply changes**.
4. Select **Open configured VSM address** and sign in again at the new address. Sessions at the old address do not carry over, and the old address no longer accepts sign-in or changes (`origin_not_allowed`).
5. In **Settings > Sign-in & account**, review the OIDC redirect and logout URLs, and update your identity provider registration.
6. For Systems already onboarded, update their remote-syslog destination if they use the old name.

### Verify

- **Current identity** shows the new name, and the browser accepts the certificate at the new address.
- A setting saved at the new address succeeds.

### Undo or recover

- Change the identity back with the same procedure.
- If you cannot sign in at either address, use the appliance console: **Identity, TLS and proxy > Set appliance identity (FQDN)**.

## Change the appliance address

Use this procedure when the appliance moves to a new IP address, for example from DHCP to a static address after deployment.

**Applies to:** Appliance

**Required role:** Console access to the appliance

### Before you begin

- Know whether the VSM URL uses a DNS name or an IP address. The console **Status** screen shows it as **VSM URL**.
- If the VSM URL uses an IP address and you installed your own certificate, install a certificate that covers both the current and the new address, or change the VSM URL to a DNS name, before you change the address. The console refuses the address change until you do, because it cannot reissue a certificate it did not generate.

### Steps

1. Open **Network** in the console TUI.
2. Select the interface and press **Enter**. Enter the new address, gateway, and DNS settings.
3. Read the confirmation and type `yes` to apply it.
   - If the VSM URL uses an IP address, the confirmation shows that the VSM URL moves to the new address. VSM generates a new self-signed certificate for it, and browsers show a certificate warning once.
   - If the VSM URL uses a DNS name, the URL does not change.
4. Wait while the console applies the change. The console restarts k3s so it registers the new node address. It waits until VSM services can reach Kubernetes again, and then moves an IP-based VSM URL. VSM is unavailable for a few minutes. Do not reboot.
5. If the VSM URL uses a DNS name, point that name at the new address in DNS. Until DNS is available, you can add the name to the hosts file of the workstation you sign in from.
6. If you configured single sign-on and the VSM URL changed, update the redirect URLs. Update them in your identity provider and in **Settings > Sign-in & account**.
7. For Systems already onboarded, update their remote syslog destination to the new appliance address. VSM sends new Systems the address in **Settings > Onboarding & syslog > Syslog advertised host**. Managed Systems must be able to resolve that address. Use an IP address there until their DNS can resolve the appliance name.

### Verify

- The console shows `Network configuration applied`, and the **Network** screen does not show **ACTION REQUIRED**.
- The console **Status** screen shows all pods ready.
- You can sign in at the VSM URL.

### Undo or recover

- To return to the previous address, repeat this procedure with that address.
- If the console reports that k3s did not re-register, or that the VSM URL could not be moved, the network change is already applied. Fix the reported problem, then press **u** on the **Network** screen to set the VSM URL to the new address. If services still cannot reach Kubernetes, restart the appliance from the console: open **OS security updates**, press **r**, and type `REBOOT`.
