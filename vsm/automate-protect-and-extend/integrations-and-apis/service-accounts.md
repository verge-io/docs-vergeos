---
title: "Create service accounts and API tokens"
description: "Create read-only service accounts and API tokens for tools that call the VSM API, such as reporting or CMDB integrations."
semantic_keywords:
  - "create VSM service account API token"
  - "VSM read-only API access for CMDB reporting"
  - "revoke VSM API token"
  - "VSM API reference"
use_cases:
  - create_service_account
  - issue_api_token
  - revoke_api_access
  - connect_cmdb
tags:
  - vsm
  - service-accounts
  - api-tokens
  - api
  - integrations
  - rbac
  - read-only
categories:
  - VSM
  - Integrations and APIs
---

# Create service accounts and API tokens

Service accounts are read-only identities for tools that call the VSM API, such as reporting or CMDB integrations. Their tokens cannot run actions or change anything.

**Applies to:** Both

**Required role:** Platform administrator at global scope

## Create a service account and token

1. Open **Settings > Service accounts** and select **New service account**.
2. Enter a name and choose its scope: global, System group, tag, or System. To find an ID, open the System and look under **Technical details > System ID**. The interface does not show System group and tag IDs. To find one, sign in and open `https://<vsm-domain>/api/fleet-organization`. Copy the `id` from the `groups` or `tags` list.
3. Select **Mint token**.
4. Give the token a purpose-specific name and an expiration.
5. Copy the token into the consuming tool's secret store. VSM shows it only once.

After that, VSM shows only the token's prefix, expiry, last use, and status.

## Verify

Call the API with the token in an `Authorization: Bearer <api-token>` header, for example:

```bash
curl --fail -H "Authorization: Bearer <api-token>" https://vsm.example.com/api/sites
```

The response lists only Systems within the account's scope.

## Revoke access

- **Revoke** a token to stop one integration.
- **Disable** the service account to stop all of its tokens.

Track token expiry in **Settings > Credentials** and replace tokens before they expire.

## API reference

The live API documentation is available from **API documentation** on the **Service accounts** page, or at `https://<vsm-domain>/api/docs`.
