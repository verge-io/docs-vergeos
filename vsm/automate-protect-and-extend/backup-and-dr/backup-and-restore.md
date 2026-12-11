---
title: "Back up and restore the appliance"
description: "How the appliance backs up VSM each night, how to copy backups off the appliance, and how to restore one into a new appliance."
semantic_keywords:
  - "VSM appliance nightly backup"
  - "copy VSM appliance backups off appliance"
  - "restore VSM backup into new appliance"
  - "VSM appliance backup budget retention"
use_cases:
  - review_nightly_backups
  - copy_backups_off_appliance
  - restore_appliance_backup
  - verify_restore
tags:
  - vsm
  - appliance
  - backup
  - restore
  - disaster-recovery
  - retention
categories:
  - VSM
  - Backup and DR
---

# Back up and restore the appliance

The appliance backs up VSM every night. You copy the backups off the appliance and, when needed, restore one into a new appliance.

**Applies to:** Appliance

**Required role:** Root access to the appliance shell

## What the appliance backs up

Each night at 02:15 appliance time (UTC unless you changed the time zone), with up to 15 minutes of random delay, the appliance writes `/var/lib/vsm/backups/vsm-backup-<stamp>-scheduled.tar.gz`. Each backup contains the VSM database, application secrets, the deployment configuration, the appliance identity and certificate configuration, and saved outbound proxy credentials.

The appliance keeps the latest seven scheduled backups and the latest pre-update backup. Each update replaces the previous pre-update backup. If a new backup does not fit the backup budget (8 GiB on a 200 GiB disk), the appliance deletes older backups first. It always keeps the newest backup. If the next backup cannot fit even then, copy backups off or [grow the disk](../../run-the-platform/appliance/storage.md).

Backups contain the credential master key and are enough to take control of VSM. Treat them as secrets.

## Copy backups off the appliance

The appliance does not push backups anywhere. Schedule a copy from a system you control.

1. Copy new files from `/var/lib/vsm/backups/` to protected storage, for example with `scp` or `rclone` on a schedule. The files are readable only by root.
2. Encrypt the copies at rest and restrict access to them.
3. Monitor that new files keep arriving.
4. Copy any pre-update backup you want to keep before the next update replaces it.
5. Record the VSM version that was running when each backup was created, for example in the folder name. A backup does not record its version, and you restore into an appliance of the same version. For a pre-update backup, that is the version before the update: note it before you start an update. The console **Status** screen and **Settings > Updates** show the installed version.

### Verify

Periodically [restore a backup](#restore-a-backup) into an isolated appliance and check sign-in, inventory, and System credential validation.

## Restore a backup

{% hint style="warning" %}
Restore into a new appliance. Do not restore over an appliance that manages Systems.
{% endhint %}

### Before you begin

- Deploy a new appliance from the **same** VSM version as the backup, and let first boot finish. Do not onboard any Systems on it. The restore does not run database migrations, so a newer appliance would start against an older schema. After you verify the restore, [update VSM](../../run-the-platform/appliance/updates.md) as usual.
- Copy the backup file onto the new appliance, outside `/root/vsm-restore`. The script deletes that folder when it finishes.
- Keep the source appliance powered off so two installations do not manage the same Systems.

### Steps

1. Open a root shell on the new appliance.
2. Save the script below as `/root/vsm-restore.sh` and set `BACKUP` to your backup path. Do not paste it directly into the shell: it exits on the first error.
3. Run `bash /root/vsm-restore.sh`. The script stops VSM and restores the secrets and configuration. It then recreates and restores the database, restores the installation identity, and starts VSM again.

   ```bash
   set -euo pipefail
   umask 077
   BACKUP=/path/to/vsm-backup-<stamp>-<label>.tar.gz
   RESTORE_DIR=/root/vsm-restore
   mkdir -p "$RESTORE_DIR"
   BACKUP_SUM=$(sha256sum "$BACKUP" | cut -d' ' -f1)
   # A re-run must use the same backup file as the first run.
   [ ! -f "$RESTORE_DIR/preflight-passed" ] ||
     [ "$(cat "$RESTORE_DIR/preflight-passed")" = "$BACKUP_SUM" ] || {
       echo "$RESTORE_DIR belongs to a restore of another backup file" >&2; exit 1;
     }
   # Unpack into a clean folder on every run.
   B="$RESTORE_DIR/backup"
   rm -rf "$B"
   mkdir "$B"
   tar -xzf "$BACKUP" -C "$B"
   export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

   read -r FRESH_INSTALLATION_ID EXPORTER_NAMESPACE < <(
     helm -n vsm get values vsm --all -o json |
       python3 -c 'import json,sys; v=json.load(sys.stdin); print(v["installationIdentity"]["id"], v["exporter"]["namespace"])'
   )

   # This procedure requires a fresh destination without managed Systems.
   # The checks run once; a re-run after a failure skips them.
   if [ ! -f "$RESTORE_DIR/preflight-passed" ]; then
   OWNER=$(kubectl get namespace "$EXPORTER_NAMESPACE" \
     -o jsonpath='{.metadata.labels.vsm\.verge\.io/installation-id}')
   [ "$OWNER" = "$FRESH_INSTALLATION_ID" ] || {
     echo 'exporter namespace is not owned by the fresh destination' >&2; exit 1;
   }
   EXPORTER_WORKLOADS=$(kubectl -n "$EXPORTER_NAMESPACE" get deploy,sts,ds,job,cronjob,pod -o name)
   [ -z "$EXPORTER_WORKLOADS" ] || {
     echo 'exporter namespace contains workloads; use a fresh destination' >&2; exit 1;
   }
   kubectl -n vsm get deploy \
     -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.replicas}{"\n"}{end}' \
     > "$RESTORE_DIR/replicas"
   awk '$2 != 0 { up = 1 } END { exit !up }' "$RESTORE_DIR/replicas" || {
     echo 'VSM is already stopped; cannot record its replica counts' >&2; exit 1;
   }
   printf '%s' "$BACKUP_SUM" > "$RESTORE_DIR/preflight-passed"
   fi
   systemctl stop vsm-app-updates.service vsm-configuration.service
   kubectl -n vsm scale deploy --all --replicas=0
   kubectl -n vsm apply -f "$B/secrets.json"
   for name in configuration-values.json fqdn; do
     [ ! -f "$B/$name" ] || install -m 600 "$B/$name" "/var/lib/vsm/$name"
   done
   [ ! -f "$B/answers.env" ] || install -m 600 "$B/answers.env" /etc/vsm/answers.env
   mkdir -p /var/lib/vsm/configuration
   # Restore ownership with the TLS Secret; older backups may omit these markers.
   for name in bootstrap-fingerprint customer-fingerprint; do
     rm -f "/var/lib/vsm/configuration/$name"
     [ ! -f "$B/$name" ] || install -m 600 "$B/$name" "/var/lib/vsm/configuration/$name"
   done


   # Recover proxy inputs, then regenerate consumers for this destination.
   # Do not overwrite the fresh k3s environment or replay an old recovery snapshot.
   if [ -d "$B/proxy-host" ]; then
     PROXY_ROOT="$B/proxy-host"
     rm -f /etc/vsm/egress-proxy.env
     [ ! -f "$PROXY_ROOT/etc/vsm/egress-proxy.env" ] || install -m 600 "$PROXY_ROOT/etc/vsm/egress-proxy.env" /etc/vsm/egress-proxy.env
     rm -rf /usr/local/share/ca-certificates/vsm-outbound
     [ ! -d "$PROXY_ROOT/usr/local/share/ca-certificates/vsm-outbound" ] || cp -a "$PROXY_ROOT/usr/local/share/ca-certificates/vsm-outbound" /usr/local/share/ca-certificates/
     update-ca-certificates
     /usr/local/bin/vsm-tui --initialize-proxy-apps
     touch /var/lib/vsm/egress-prepared.done
   fi

   PG_SUPERPASS=$(kubectl -n vsm get secret vsm-database \
     -o go-template='{{index .data "postgres-password"}}' | base64 -d)
   PG_APPPASS=$(kubectl -n vsm get secret vsm-database \
     -o go-template='{{index .data "app-password"}}' | base64 -d)
   kubectl -n vsm exec -i vsm-postgres-0 -- \
     psql -U vsm -d postgres -v ON_ERROR_STOP=1 \
       -v "vsm_password=$PG_SUPERPASS" \
       -v "app_password=$PG_APPPASS" <<'SQL'
   SELECT pg_terminate_backend(pid) FROM pg_stat_activity
     WHERE datname = 'vsm' AND pid <> pg_backend_pid();
   DROP DATABASE IF EXISTS vsm;
   ALTER ROLE vsm PASSWORD :'vsm_password';
   ALTER ROLE vsm_app PASSWORD :'app_password';
   CREATE DATABASE vsm OWNER vsm;
   SQL

   gzip -cd "$B/vsm.sql.gz" |
     kubectl -n vsm exec -i vsm-postgres-0 -- \
       psql -U vsm -d vsm -v ON_ERROR_STOP=1

   # The retained Secret, Helm contract, and exporter ownership must agree.
   RESTORED_INSTALLATION_ID=$(kubectl -n vsm get secret vsm-installation-identity \
     -o jsonpath='{.data.id}' | base64 -d)
   export RESTORED_INSTALLATION_ID
   python3 - <<'PY'
   import os
   import uuid
   from pathlib import Path
   import yaml
   uuid.UUID(os.environ["RESTORED_INSTALLATION_ID"])
   path = Path("/var/lib/vsm/values.yaml")
   values = yaml.safe_load(path.read_text())
   values["installationIdentity"]["id"] = os.environ["RESTORED_INSTALLATION_ID"]
   path.write_text(yaml.safe_dump(values, sort_keys=False))
   PY
   kubectl label namespace "$EXPORTER_NAMESPACE" \
     "vsm.verge.io/installation-id=$RESTORED_INSTALLATION_ID" --overwrite
   # The database is fully restored before Helm may restart any writer.
   helm upgrade vsm /opt/vsm/chart -n vsm --reuse-values --no-hooks \
     -f /var/lib/vsm/configuration-values.json \
     --set-string installationIdentity.id="$RESTORED_INSTALLATION_ID"
   while read -r deployment replicas; do
     kubectl -n vsm scale "deploy/$deployment" --replicas="$replicas"
   done < "$RESTORE_DIR/replicas"
   while read -r deployment _; do
     kubectl -n vsm rollout status "deploy/$deployment" --timeout=15m
   done < "$RESTORE_DIR/replicas"
   systemctl start vsm-app-updates.service vsm-configuration.service
   rm -rf "$RESTORE_DIR"
   ```

   If any command fails, leave VSM stopped, fix the error, and run `bash /root/vsm-restore.sh` again. A re-run keeps the original replica counts and skips the fresh-destination checks. Do not start VSM on a partial restore. Do not remove the identity checks to make a mismatched restore start.

   `/root/vsm-restore` holds unpacked secrets and the original replica counts until the script succeeds. Do not delete it to retry. If you abandon the restore, delete it with `rm -rf /root/vsm-restore` and discard this appliance; start again on a new one.

### Verify

- You can sign in to VSM with the restored `vsmadmin` password.
- **Manage > Systems** lists your Systems, and they synchronize.
- System credentials validate.

If the restored appliance has a different address or name than the original, update its identity first. See [Manage appliance identity and certificates](../../run-the-platform/appliance/identity-and-certificates.md). Then update each managed System's remote syslog destination.
