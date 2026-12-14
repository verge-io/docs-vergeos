---
title: "Recover administrator access"
description: "Reset the vsmadmin password from the appliance shell or Kubernetes when no platform administrator can sign in."
semantic_keywords:
  - "reset vsmadmin password"
  - "VSM locked out no administrator"
  - "recover VSM admin access Kubernetes appliance"
use_cases:
  - reset_vsmadmin_password
  - recover_administrator_access
  - prevent_administrator_lockout
tags:
  - vsm
  - authentication
  - vsmadmin
  - password-reset
  - recovery
  - break-glass
categories:
  - VSM
  - Authentication
---

# Recover administrator access

Use this procedure when no one can sign in as a platform administrator. For example, the `vsmadmin` password is lost, or single sign-on is unavailable and no other administrator can sign in locally.

**Applies to:** Both

**Required role:** Administrative shell access to the deployment: root on the appliance, or `kubectl exec` rights in the VSM namespace on Kubernetes

## Before you begin

- Confirm the problem is sign-in, not routing, TLS, or a failed database or cache. If the sign-in page does not load, see [Troubleshoot the appliance](../appliance/troubleshooting.md) or [Troubleshoot the installation](../../plan-and-deploy/implementation-guide/kubernetes.md#troubleshoot-the-installation).
- Take a backup: [appliance](../../automate-protect-and-extend/backup-and-dr/backup-and-restore.md) or [Kubernetes](../../plan-and-deploy/implementation-guide/kubernetes.md#back-up-vsm).
- Have a second person confirm you are working on the intended deployment, and record the change in your own ticketing system.

## Steps

1. Open a shell.
   - **Appliance:** in the appliance console choose **Drop to shell**, or connect with SSH, then run `sudo -i` and `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`.
   - **Kubernetes:** use a workstation with `kubectl` access to the VSM namespace.
2. Run the following. It prompts for the new password without saving it in shell history.

   ```bash
   printf 'New vsmadmin password: ' >&2
   IFS= read -r -s VSM_RECOVERY_PASSWORD
   printf '\n' >&2
   printf '%s\n' "$VSM_RECOVERY_PASSWORD" | kubectl -n vsm exec -i deploy/vsm-api -- \
     ./apps/api/node_modules/.bin/tsx --conditions=vsm-source \
     apps/api/src/auth/recover-local-user.ts
   unset VSM_RECOVERY_PASSWORD
   ```

   Use at least 12 characters, the same rule as the sign-in page. The recovery command does not check the length for you. If you installed with a different namespace or Helm release name, change `-n vsm` and `deploy/vsm-api` (`deploy/<release>-api`) to match.

The command sets the new password, ends existing sessions for `vsmadmin`, and records the recovery in the audit log without the password.

## Verify

- You can sign in as `vsmadmin` with the new password.
- **Settings > Roles & organization** shows the global **Platform administrator** binding for `vsmadmin`.
- **Audit** shows the recovery event.
- Store the new password in your password manager.

## Prevent lockout

- Keep `vsmadmin` and its global binding. VSM does not let you remove the last global platform administrator or demote yourself.
- Give at least one other person platform administrator access, and verify they can sign in.
- Do not edit VSM users or bindings directly in the database.
