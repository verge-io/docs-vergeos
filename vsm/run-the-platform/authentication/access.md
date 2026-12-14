---
title: "Control access"
description: "Grant access in VSM by binding roles to users and groups at global, System group, tag, or System scope."
semantic_keywords:
  - "VSM role bindings users groups"
  - "VSM access scope System group tag"
  - "grant read-only access VSM"
  - "VSM RBAC roles and scopes"
use_cases:
  - grant_access_to_users_and_groups
  - create_system_group
  - create_tag
  - plan_access_scopes
  - revoke_access_binding
tags:
  - vsm
  - access-control
  - rbac
  - roles
  - role-bindings
  - system-groups
  - tags
categories:
  - VSM
  - Authentication
---

# Control access

Access in VSM is a **role** granted at a **scope**. You grant it with access bindings in **Settings > Roles & organization**. A user can have several bindings.

**Applies to:** Both

**Required role:** Platform administrator at global scope to change groups, tags, and bindings. Other users see a read-only view.

## Roles

| Role | What it allows |
| --- | --- |
| **Platform administrator** | Full VSM control across all Systems, including access, retention, onboarding, and service accounts |
| **System administrator** | Read and operate assigned Systems, including actions on them |
| **Tenant operator** | Read assigned inventory and run supported VM actions in the assigned scope |
| **Read only** | Read inventory and operational evidence in the assigned scope; no actions |
| **Observability administrator** | Observability-focused access in the assigned scope; no actions on Systems. Retention settings still require **Platform administrator**. |

A role applies only to the Systems its binding covers. For example, a user is **System administrator** on one System and **Read only** on another. That user can run actions, open VM consoles, change Reclaim exclusions, and re-verify telemetry only on the first. VSM refuses those requests on the second. A write role bound to a cluster or tenant applies only to the VMs and nodes in that cluster or the VMs in that tenant.

## Scopes

In **Settings > Roles & organization**, a binding's **Selector kind** sets its scope:

- **Global**: every System;
- **System group**: a collection with a shared owner or policy, such as `Production East`;
- **Tag**: an overlapping attribute, such as environment, region, or criticality;
- **System**, **Cluster**, or **Tenant**: one specific System, cluster, or tenant.

The **Platform administrator** role is always global; VSM sets the scope to **Global** and disables the selector. Prefer System groups and tags over single-System bindings: they stay correct as Systems are added.

A **deny** binding removes a matching System group, tag, System, cluster, or tenant from a user's allow bindings. It has two limits:

- a deny at **Global** scope has no effect;
- a deny does not restrict a user who has **Platform administrator** at global scope. To restrict that user, remove the Platform administrator binding.

Use deny bindings sparingly; overlapping groups and tags make the result hard to predict. Prefer small, explicit allow groups.

## Plan access

1. Decide whether you grant access to individual users (their OIDC subject), to OIDC groups, or both. Granting to groups lets your identity provider manage membership.
2. Define operational boundaries, such as production and lab, region, customer, or business unit.
3. Use System groups for stable collections and tags for overlapping attributes.
4. Give each person the narrowest role and scope that lets them do the job.
5. Test with a non-administrator account before you widen access.
6. Review bindings when a person changes jobs, a group changes meaning, or a System changes owner.

## Create a System group

1. Open **Settings > Roles & organization** and select **New group**.
2. Enter a name and a description.
3. In the group's row, select the member Systems.

Deleting a group removes it from its Systems and can change who has access. Review its **Affected** count and bindings first.

## Create a tag

1. Select **New tag**.
2. Enter a name, an optional category, a color, and a description.
3. In the tag's row, select the member Systems.

Keep categories consistent. For example, use the category `environment` with the tags `production`, `staging`, and `lab`.

## Grant access

### Before you begin

- [Single sign-on](single-sign-on.md) is enabled, and the user has signed in once, or you know the exact OIDC group value your provider sends.
- The System group or tag you want to grant exists, if you scope the binding to one.

### Steps

1. Select **New binding**.
2. Choose the subject type: **user** or **group**.
3. In **Subject ID**, enter the exact subject:
   - for a user, the OIDC subject (`sub`) VSM shows for that user;
   - for a group, the group value exactly as your provider sends it in the `groups` claim. For example, Keycloak sends `site_admin` for a group named `site_admin` unless its group mapper is set to send the full path (`/site_admin`).
4. Choose a role.
5. Choose **allow** or **deny**.
6. Choose the **Selector kind** and **Selector**, then create the binding.

   **Platform administrator** is always global, and always a grant: choose **allow**, and check that the confirmation preview says grant. VSM asks you to confirm by typing the subject identifier. To take the role away, select **Revoke** on the existing binding; do not create a deny.

A binding change applies on the user's next request. A change to the user's groups in your identity provider applies after their session refreshes or they sign in again.

### Verify

Have the user, or a test account with the same group, sign in and check that:

- **Manage > Systems** lists exactly the Systems in scope;
- an action they should be allowed to run is offered, and one they should not run is refused.

### Undo

Delete the binding, or select **Revoke** for a **Platform administrator** binding, which also asks for typed confirmation. The change applies on the user's next request.

## Security practices

- Review platform administrators and deny bindings regularly.
- Keep `vsmadmin` for recovery and give at least two people platform administrator access.
- Revoke temporary VergeOS API keys used for onboarding after use.
- Rotate service account tokens and System credentials before they expire.
- The assistant is subject to the same access rules as the rest of VSM; it never grants extra authority.
