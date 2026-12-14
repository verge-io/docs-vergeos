---
title: "Configure single sign-on"
description: "Connect VSM to your identity provider with OpenID Connect so users sign in with their organization accounts."
semantic_keywords:
  - "VSM OpenID Connect single sign-on"
  - "configure OIDC identity provider VSM"
  - "VSM SSO redirect URL client secret"
  - "change vsmadmin password"
use_cases:
  - configure_single_sign_on
  - connect_identity_provider
  - verify_sso_sign_in
  - recover_from_sso_misconfiguration
  - change_vsmadmin_password
tags:
  - vsm
  - sso
  - oidc
  - authentication
  - identity-provider
  - sessions
  - vsmadmin
categories:
  - VSM
  - Authentication
---

# Configure single sign-on

VSM has one built-in account, `vsmadmin`, for setup and recovery. Everyone else signs in through your organization's identity provider using OpenID Connect (OIDC). Configure your provider first, then connect VSM to it, test it, and enable it.

**Applies to:** Both

**Required role:** Platform administrator at global scope

## How sign-in works

- **Local sign-in** is always available. After first setup, the sign-in page shows a username and password form for `vsmadmin`. Keep this account for recovery even after you enable single sign-on.
- **Single sign-on** is optional. When it is enabled, the sign-in page also offers your provider. VSM identifies each user by the provider's stable subject (`sub`) claim and, optionally, by group membership from a `groups` claim.
- A user who can sign in sees nothing until an administrator gives them access. See [Control access](access.md).

## Configure your identity provider

Register VSM as a confidential web application (authorization code flow with a client secret) in your provider, such as Microsoft Entra ID, Okta, or Keycloak.

| Setting | Value |
| --- | --- |
| Redirect URI | `https://<vsm-domain>/auth/callback` |
| Post-logout redirect URI | `https://<vsm-domain>/logged-out` |
| Scopes | `openid`, `profile`, `email`, `offline_access` |
| Refresh tokens | Allowed. VSM requires a refresh token, and every refresh response must include a new ID token and a new refresh token. Entra ID and Okta issue one only when the client is allowed `offline_access`. |
| Claims | A stable `sub` and `preferred_username` in the ID token. If you will grant access by group, include a `groups` array in the ID token. |

Replace `<vsm-domain>` with the exact DNS name users browse to. Both URIs must use HTTPS. VSM refuses HTTP issuer and redirect URLs.

Record the **issuer URL**, **client ID**, and **client secret**. For Entra ID, the issuer URL ends in `/v2.0`.

VSM may need a proxy to reach your provider, or the provider may use a private CA. If so, configure that first: see [Configure an outbound proxy](../appliance/outbound-proxy.md) (appliance) or the outbound proxy and CA values in [Install VSM on Kubernetes](../../plan-and-deploy/implementation-guide/kubernetes.md#outbound-proxy-optional).

## Connect VSM to your provider

1. Sign in as `vsmadmin` and open **Settings > Sign-in & account**.
2. Under **Single sign-on**, enter the **Display name**, **Issuer URL**, **Client ID**, and **Client secret**. Enter the **Redirect URL** (`https://<vsm-domain>/auth/callback`) and **Post-logout redirect URL** (`https://<vsm-domain>/logged-out`) exactly as you registered them with your provider.
3. Select **Save candidate**. The status shows **SSO: candidate saved, not tested**. The client secret is stored encrypted and never shown again.
4. Select **Test sign-in** and sign in at your provider in the same browser. You have five minutes. VSM returns to **Sign-in & account** and shows **Test sign-in succeeded** or **Test sign-in failed** with the reason. After a successful test, the status shows **SSO: tested, ready to enable**. Editing the configuration again clears the test result.
5. Select **Enable SSO**. The status shows **SSO: enabled, restart pending**.
6. Restart the VSM API so it loads the new configuration.
   - **Kubernetes:** `kubectl -n <namespace> rollout restart deploy/<release>-api` (`-n vsm` and `deploy/vsm-api` with the default names)
   - **Appliance:** in the appliance console, open **Services** and select **Restart VSM stack**. VSM is briefly unavailable.

## Verify

- The status shows **SSO: enabled**.
- In a private browser window, the sign-in page offers your provider, and you can sign in with it.
- Local sign-in as `vsmadmin` still works.
- An SSO session survives a token refresh. VSM refreshes the session on a request made from about five minutes before the ID token expires. Stay signed in and keep using VSM until after your first ID token has expired (your provider's ID token lifetime, often one hour), and confirm that you are not signed out.

A user who signs in before they have access sees no Systems. Give them access next: [Control access](access.md).

## Undo or recover

- Select **Disable SSO** and restart the API. Local sign-in is unaffected.
- If a test fails, the page shows a short reason. The provider's full error is in the VSM API log for that request.
- If a test reports that it expired or was already used, start **Test sign-in** again. Using the browser **Back** button to return to a finished test causes this.
- If sign-in loops or reports an invalid redirect, check that the browser address, the TLS certificate, the registered redirect URIs, and the VSM DNS name all match.
- If your provider is unavailable, sign in as `vsmadmin`. See [Recover administrator access](recover-access.md).

## Sessions

A session lasts at most the **Maximum session length** set in **Settings > Sessions & limits** (8 hours by default), measured from sign-in. Refreshing the token does not extend it. Shortening the value ends older sessions.

VSM refreshes group membership each time it refreshes a user's token. A group change in your provider takes effect at the next refresh or sign-in, not immediately.

## Change the `vsmadmin` password

1. Sign in as `vsmadmin` and open **Settings > Sign-in & account**.
2. Under **Local password**, enter **Current password**, **New password**, and **Confirm new password**, and save.

Changing the password ends all other sessions for `vsmadmin`.
