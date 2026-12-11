---
title: "Install VSM on Kubernetes"
description: "Install VSM with its Helm chart on a Kubernetes cluster you operate, including profiles, prerequisites, values, upgrades, and troubleshooting."
semantic_keywords:
  - "install VSM Helm chart Kubernetes"
  - "VSM Kubernetes prerequisites network paths DNS TLS"
  - "VSM Helm values file Ingress Gateway API syslog"
  - "VSM air-gapped installation private registry"
  - "VSM external PostgreSQL Secrets"
use_cases:
  - install_vsm_on_kubernetes
  - choose_deployment_profile
  - create_helm_values_file
  - configure_external_secrets
  - install_air_gapped
  - verify_kubernetes_deployment
tags:
  - vsm
  - kubernetes
  - helm
  - installation
  - deployment
  - tls
  - gateway-api
  - ingress
  - air-gapped
  - postgresql
categories:
  - VSM
  - Deployment
---

# Install VSM on Kubernetes

Install VergeOS Multi System Manager (VSM) with its Helm chart on a Kubernetes cluster you operate. This page assumes you already administer Kubernetes, Helm, DNS, TLS, and an image registry; it covers what VSM needs, not how those tools work. If your organization does not run those services, use the [VSM appliance](appliance.md).

**Applies to:** Kubernetes

**Required role:** Cluster administrator for the VSM namespaces

## Choose a deployment profile

VSM uses one Helm chart with two profiles:

| Profile | Intended use | Data services |
| ------- | ------------ | ------------- |
| Starter | Smaller production environments, evaluations, and teams that want one managed release | PostgreSQL, Valkey, Temporal, VictoriaMetrics, and VictoriaLogs run in the VSM namespace |
| Scale | Larger or highly available deployments | You provide PostgreSQL, Valkey, Temporal, and the telemetry stores as external services |

This page walks through the starter profile. The scale profile uses the same sequence with `examples/values-scale.yaml`; see [Use the scale profile](#use-the-scale-profile).

The chart runs several replicas of the stateless VSM services, but the starter profile's in-cluster database is not highly available. Choose the scale profile when your availability and recovery requirements demand it.

## Prerequisites

Prepare the following before installing:

- Kubernetes 1.27 or newer.
- Schedulable capacity for the VSM resource requests: about 2 CPU and 11.9 GiB of memory for the starter profile, with no single pod requesting more than 2 GiB. Pods that do not fit stay Pending. This also applies when you upgrade from an earlier VSM release that did not set resource requests.
- Helm 3.16 or newer.
- A default StorageClass, or a StorageClass name for `global.storageClass`. The configuration controller also requests a 1 GiB ReadWriteOnce volume by default.
- A conformant Kubernetes Gateway API controller, or an Ingress controller. Both north-south paths are supported.
- A stable DNS name such as `vsm.example.com`.
- A trusted TLS certificate for that name.
- An HTTPS OIDC provider and client registration, if you use single sign-on. See [Configure single sign-on](../../run-the-platform/authentication/single-sign-on.md).
- Access to the VSM release chart and container images.
- A load-balancer address, routable node address, or other stable TCP endpoint for VergeOS remote syslog.
- Network reachability between VSM and every managed VergeOS System.
- Optional: an outbound forward proxy, if sign-in, AI provider, or notification traffic must leave through one.

### Required network paths

| Source                    | Destination                  |                     Port | Purpose                                     |
| ------------------------- | ---------------------------- | -----------------------: | ------------------------------------------- |
| Browser                   | VSM Gateway or Ingress       |                  TCP 443 | UI, API, and OIDC callback                  |
| VSM API                   | Optional OIDC provider       |                  TCP 443 | Discovery, login, refresh, and logout       |
| VSM workers and exporters | VergeOS Systems              |                  TCP 443 | Inventory, metrics, validation, and actions |
| VergeOS Systems           | VictoriaLogs syslog endpoint |      TCP 8094 by default | Remote logs                                 |
| VSM agent                 | Configured model provider    | TCP 443 or provider port | Optional contextual assistant               |
| Kubernetes nodes          | Image registry               | TCP 443 or registry port | Pull release images                         |
| VSM API, agent, and delivery worker | Optional outbound proxy | Proxy port | Sign-in, AI provider, and HTTP notification traffic when `global.egressProxy` is enabled |

Remote syslog is raw TCP. It does not pass through the HTTP Gateway or Ingress. Plan a dedicated Service and firewall rule for it.

The outbound proxy never carries traffic to managed VergeOS Systems, exporters, internal dependencies, or SMTP. Those paths stay direct.

## Prepare DNS and TLS

1. Point the VSM DNS name at the Gateway or Ingress address.
2. Create or obtain a trusted TLS certificate for that exact name.
3. Optional: register a confidential OIDC client. Unless you override the chart values, use these URLs:
   - Redirect URI: `https://<vsm-domain>/auth/callback`
   - Post-logout redirect URI: `https://<vsm-domain>/logged-out`

4. Configure the client to provide stable `sub` and username claims. If you will assign access to identity-provider groups, include a `groups` array in the ID token.
5. Record the OIDC issuer URL, client ID, and client secret for setup after first login.

Production VSM refuses HTTP OIDC issuer and redirect URLs. The public browser origin, TLS certificate, redirect URIs, and `global.domain` must all agree. Publish and share only the `https://<vsm-domain>` URL. If the edge also listens on port 80, configure it only to redirect immediately to the HTTPS origin.

## Obtain the release

VSM releases are published anonymously at `charts.vergeos.com`: the Helm chart, VSM images, and the third-party images VSM uses. No registry credentials are needed. Install the exact version VergeIO gives you.

```bash
VSM_VERSION='<version>'  # the exact version VergeIO gives you
helm show chart oci://charts.vergeos.com/charts/vsm --version "$VSM_VERSION"
```

Pull and unpack the chart to get its example values files:

```bash
helm pull oci://charts.vergeos.com/charts/vsm --version "$VSM_VERSION" --untar
ls vsm/examples/
```

Use `values-starter.yaml` or `values-scale.yaml` from the same chart version. Do not reuse an example from a different release.

### Air-gapped installations

Mirror the chart and every image listed in the release manifest into your private registry. Set `global.imageRegistry` to that mirror, set `global.imageRegistryLayout=mirror`, and set `license.reportingMode=air_gapped`.

A mirrored image keeps its path without the source registry host. For example, `ghcr.io/verge-io/vergeos-exporter:2.1.3` is pulled from `<registry>/verge-io/vergeos-exporter:2.1.3`, and `ghcr.io/verge-io/vsm/api:<version>` from `<registry>/vsm/api:<version>`. Do not create nested paths such as `<registry>/ghcr.io/...`.

A full image mirror alone does not make an installation air-gapped. With the public registry, keep `license.reportingMode=connected`.

## Create a values file

Start from the example, not the chart defaults:

```bash
cp vsm/examples/values-starter.yaml vsm-values.yaml
```

The example files set a sample `installationIdentity.id`. Clear it, as shown below, unless you deliberately pin your own UUID.

At minimum, review and change:

```yaml
global:
  profile: starter
  nodeEnv: production
  domain: vsm.example.com
  storageClass: fast-encrypted
  imageRegistry: charts.vergeos.com
  imageRegistryLayout: hosted
  imagePullSecrets: []

license:
  reportingMode: connected

gateway:
  enabled: true
  className: istio
  tls:
    enabled: true
    existingSecret: vsm-tls

installationIdentity:
  # Leave empty: Helm generates a unique ID on first install and keeps it
  # in a retained Secret. To pin it, paste the output of uuidgen once.
  id: ""
  existingSecret: vsm-installation-identity
  key: id

telemetry:
  enabled: true
  victoriaLogs:
    persistence:
      enabled: true
    syslogService:
      # This must be reachable from every VergeOS System.
      advertisedHost: logs.example.com
      # LoadBalancer, or NodePort where no load-balancer provider exists.
      type: LoadBalancer
      loadBalancerIP: ""
      # Limit syslog to the VergeOS management networks. Empty allows all.
      loadBalancerSourceRanges:
        - <VergeOS management CIDR>
      # nodePort: 30894   # required when type is NodePort
```

### Use an Ingress controller instead of Gateway API

Your cluster can have an Ingress controller rather than a Gateway API controller, for example the Traefik controller that k3s installs. If so, replace the `gateway` block with `ingress`, and allow the controller's namespace to reach the API:

```yaml
gateway:
  enabled: false
ingress:
  enabled: true
  className: traefik           # your IngressClass name
  tls:
    enabled: true
    existingSecret: vsm-tls
api:
  ingressFromNamespaces: [kube-system]   # namespace where the Ingress controller runs
```

Enable only one of `gateway` and `ingress`. Without `api.ingressFromNamespaces`, the API's network policy blocks the controller and requests to `/api` fail.

### Publish the syslog endpoint

Every managed System sends its logs to VSM on raw TCP, which does not pass through the Gateway or Ingress. By default, the chart publishes the syslog Service as `LoadBalancer` on port 8094. If you have no load balancer, or port 8094 is already in use on your nodes, use a NodePort instead. VSM then advertises the node port to Systems automatically:

```yaml
telemetry:
  victoriaLogs:
    syslogService:
      advertisedHost: 203.0.113.10     # node address or DNS name every System can reach
      type: NodePort
      nodePort: 30894
```

Remote syslog is unauthenticated TCP. Allow it only from the networks your VergeOS Systems send from. On a LoadBalancer Service, use `loadBalancerSourceRanges`. On a NodePort, `loadBalancerSourceRanges` has no effect, so use a firewall in front of the nodes. With a NodePort, use your node port wherever this page mentions TCP 8094.

Controllers that support per-Gateway infrastructure propagation can opt in with `gateway.infrastructure.labels`, `annotations`, and `parametersRef`; the default render omits `spec.infrastructure`. Start with `examples/values-gateway-infrastructure.yaml`. Any referenced object is controller-specific and must exist in the VSM namespace. Confirm support with the selected controller before relying on generated load-balancer behavior.

The starter example already enables durable VictoriaMetrics and vmagent volumes, two VSM service replicas, in-chart PostgreSQL, Valkey, and Temporal. Set appropriate storage sizes and enable VictoriaLogs persistence for your retention requirements.

The assistant service always runs, even if you never use the assistant. Choose whether and how to use it after installation in **Settings > AI provider**; VSM does not include model weights. The `agent.enabled` value is ignored.

### Registry configuration

Connected installations use the hosted registry. Keep the registry and reporting mode explicit, and do not override individual image repositories:

```yaml
global:
  imageRegistry: charts.vergeos.com
  imageRegistryLayout: hosted
  imagePullSecrets: []
license:
  reportingMode: connected
```

Leave image tags blank; they follow the chart version. Air-gapped installations replace the registry with their private mirror.

### Identity and certificate management

By default (`configurationManagement.enabled: true`), the chart runs a single-replica `<release>-configuration` controller. After installation, platform administrators can change the VSM DNS name, the browser-facing HTTPS certificate, and additional outbound CAs in **Settings > Identity & certificates**. Each change is previewed, confirmed, rolled out, and verified.

The controller's Role is limited to the release namespace and the release's own workloads and configuration objects. It has no Helm-release or cluster-admin permissions. It stores operation state on its own volume (`configurationManagement.storage`, default `1Gi`; `configurationManagement.storageClass` falls back to `global.storageClass`) and in `<release>-configuration-*` Secrets and ConfigMaps.

Choose the owner of these values before installing:

- **Settings (default):** Helm values seed the initial domain, Ingress or Gateway TLS, origin allowlist, advertised syslog host, and outbound CA bundle. After the first applied Settings change, the controller saves these values and every later Helm upgrade applies the saved values instead of your values file. Make further changes in Settings.
- **Helm or GitOps only:** set `configurationManagement.enabled: false` before installation. Settings then shows these values as read-only.

#### Browser origin allowlist

VSM accepts sign-in and every change made in the browser only from the origins in `api.originAllowlist`. An origin is the exact scheme, hostname, and port the browser shows, for example `https://vsm.example.com`. Any other origin receives `403 origin_not_allowed`, and VSM makes no change.

- If you leave `api.originAllowlist` empty, VSM allows `https://<global.domain>`. A DNS name change in **Settings > Identity & certificates** updates both values together.
- If you set `api.originAllowlist` yourself, or manage values only through Helm or GitOps, update it in the same upgrade that changes `global.domain`, the Ingress or Gateway hostname, or the external URL of a reverse proxy.
- If users reach VSM through more than one name, such as a DNS name and an address, list each origin, separated by commas. Include the port when it is not 443.

To confirm the change, sign in at the new URL and save any setting. If the save returns `origin_not_allowed`, the allowlist doesn't include the URL in the browser's address bar.

{% hint style="warning" %}
Do not disable the controller on an installation that already has saved Settings changes. Do not delete its state, Secrets, or volume while workloads reference them.
{% endhint %}


### Outbound proxy (optional)

On Kubernetes, the Helm release owns proxy routing. **Settings > Outbound proxy** shows the effective configuration as read-only. It does not verify connectivity.

```yaml
global:
  egressProxy:
    enabled: true
    httpProxy: http://proxy.example.com:3128
    httpsProxy: ""
    noProxy: []
    existingSecret: vsm-egress-proxy # empty for an unauthenticated proxy
    revision: proxy-1
    classes:
      identity: true # OIDC discovery, token, and JWKS requests
      ai: true # AI provider requests
      delivery: true # Webhook, Slack, Teams, and vendor-report delivery
```

- Both proxy URLs accept `http://` or `https://` with a host and an optional port only. HTTPS destinations use `httpsProxy`, then `httpProxy`. HTTP destinations require `httpProxy`. A missing endpoint is an error; VSM never falls back to a direct connection.
- `noProxy` accepts up to 64 exact DNS names or leading-dot suffixes, each with an optional port. IP addresses, CIDRs, and wildcards are rejected.
- For Basic authentication, create a Secret in the VSM namespace with nonempty `username` and `password` keys and name it in `existingSecret`. Keep the credentials out of Helm values.
- The API, agent, and delivery worker read the configuration at startup. After you rotate the proxy Secret, change `revision` and run `helm upgrade`; changing the Secret alone does not restart those pods.
- If the proxy inspects TLS, add its issuing CA as an outbound CA (next section).

### Additional outbound CAs (optional)

Some installations need VSM to trust a private CA for outbound HTTPS, such as an internal OIDC provider, AI endpoint, webhook receiver, or TLS-inspecting proxy. If so, reference a Secret or ConfigMap in the VSM namespace that contains PEM CA certificates only:

```yaml
global:
  trustedCaBundle:
    kind: Secret
    name: corporate-ca
    key: ca.crt
    revision: "2026-10-01"
```

Public roots remain trusted. The API, agent, workers, and web server load the bundle at startup. After you replace the referenced object, change `revision` and run `helm upgrade` to restart them. This bundle does not change the certificate VSM presents to browsers. With the configuration controller enabled, a CA bundle saved in **Settings > Identity & certificates** takes precedence over this value.

## Create the namespace and external Secrets

The internal starter profile generates immutable database, session, credential master-key, and installation-identity Secrets when their configured names are absent. They are retained across uninstall and reused on upgrade. Back them up. Create only the external Secrets your deployment needs. The commands below use a release and namespace named `vsm`. To use another release name, change `RELEASE`; the commands that follow use it.

Use an approved secret manager where possible. Shell environment variables and command history are not an appropriate long-term secret store.

```bash
RELEASE=vsm
NS=vsm
kubectl create namespace "$NS"
```

Later commands use `$RELEASE` and `$NS`. In text and tables, `<release>` means the value of `$RELEASE`.

### Stable installation identity

If `installationIdentity.id` is empty, an online Helm install generates a unique UUID and retains it in the identity Secret; upgrades read the same Secret. An upgrade with a missing Secret fails rather than silently generating a new identity. For reproducible offline rendering or explicitly managed values, generate this UUID exactly once and copy it into `installationIdentity.id` in `vsm-values.yaml`. The chart stores it in the retained Secret. Preserve both through backup and disaster recovery; changing it makes existing resources appear to belong to another installation.

```bash
INSTALLATION_ID="$(uuidgen | tr '[:upper:]' '[:lower:]')"
echo "$INSTALLATION_ID"
```

Copy the same UUID into `installationIdentity.id` in `vsm-values.yaml`.

### External PostgreSQL

The internal starter needs no database Secret input. For the scale profile, create the configured Secret with `DATABASE_URL` and `VSM_DATABASE_MIGRATOR_URL` connection strings for the external PostgreSQL service. The application URL should use a least-privilege application role; the migrator URL may apply schema changes and is mounted only by migration Jobs.

### Session and credential encryption

The starter chart generates these Secrets. Back up the credential master key separately from database dumps. A database restore without the matching key cannot decrypt managed-System credentials.

### TLS

```bash
kubectl -n "$NS" create secret tls vsm-tls \
  --cert=/path/to/fullchain.pem \
  --key=/path/to/private-key.pem

```

### Agent keys

The agent service always runs. Create its turn-envelope signing keys before installation, and retain existing keys on upgrades. Configure the provider credential later through **Settings > AI provider**.

The chart reads the Secret `<release>-agent-envelope-keys`, where `<release>` is your Helm release name (`RELEASE` above). For the default release `vsm`, the Secret is `vsm-agent-envelope-keys`. To use a Secret with a different name, set `agent.envelope.existingSecret` in your values file.

```bash
KEY_DIR="$(mktemp -d)"
openssl genpkey -algorithm ed25519 -out "$KEY_DIR/envelope.pem"
openssl pkey -in "$KEY_DIR/envelope.pem" -pubout -out "$KEY_DIR/envelope.pub"

kubectl -n "$NS" create secret generic "${RELEASE}-agent-envelope-keys" \
  --from-file=current.private="$KEY_DIR/envelope.pem" \
  --from-file=current.public="$KEY_DIR/envelope.pub"

rm -rf "$KEY_DIR"
```

These commands need OpenSSL 1.1.1 or later; the LibreSSL `openssl` that ships with macOS cannot generate Ed25519 keys.

The temporary directory contains a private key. Remove it after the Secret has been stored and included in your protected recovery process.

### Private registry

Create the pull Secret named in `global.imagePullSecrets`:

```bash
kubectl -n "$NS" create secret docker-registry vsm-registry \
  --docker-server='<registry>' \
  --docker-username='<username>' \
  --docker-password='<token>'
```

Per-System exporters run in a separate namespace. If the exporter image is private, that namespace needs its own pull Secret. See [Prepare the exporter namespace](#prepare-the-exporter-namespace).

## Validate the chart before installing

The values schema rejects unknown keys, which catches many typing errors. Render locally and inspect the result without exposing it to an untrusted log system. Rendered manifests contain Secret names and configuration, but not the Secret values created above.

```bash
helm template "$RELEASE" oci://charts.vergeos.com/charts/vsm \
  --version "$VSM_VERSION" \
  -n "$NS" \
  -f vsm-values.yaml \
  > /tmp/vsm-rendered.yaml
```

Confirm that:

- `global.domain` is the intended public hostname;
- only Gateway or Ingress is enabled, not both;
- the OIDC issuer is HTTPS if you set `auth.oidc` in Helm values;
- the installation UUID matches the Secret;
- every enabled persistent component has a suitable StorageClass and size;
- `telemetry.victoriaLogs.syslogService.advertisedHost` is reachable from all managed Systems;
- image repositories resolve to the intended registry.

`helm template` does not contact the cluster, so it cannot include values saved through **Settings > Identity & certificates**. On an existing installation with saved Settings changes, the rendered domain, TLS, origin, syslog host, and CA references can differ from what an upgrade applies.

## Install VSM

```bash
helm upgrade --install "$RELEASE" oci://charts.vergeos.com/charts/vsm \
  --version "$VSM_VERSION" \
  -n "$NS" \
  -f vsm-values.yaml \
  --wait \
  --timeout 15m
```

On a first install, the `<release>-migrate-install` Job waits for PostgreSQL and applies all forward-only migrations before VSM begins serving.

## Verify the deployment

Check workloads and the migration Job:

```bash
kubectl -n "$NS" get pods
kubectl -n "$NS" wait \
  --for=condition=complete \
  "job/${RELEASE}-migrate-install" \
  --timeout=5m
kubectl -n "$NS" get deploy \
  "${RELEASE}-api" "${RELEASE}-web" "${RELEASE}-agent" \
  "${RELEASE}-sync-worker" "${RELEASE}-action-worker" "${RELEASE}-deliver-worker"
```

Pods should be Running and ready; the migration Job should be Completed. A few early worker restarts can occur while Temporal and PostgreSQL first become ready, but the restart count should stabilize.

Test public routing:

```bash
curl --fail --show-error https://<vsm-domain>/health
```

`/health` proves API liveness. The readiness endpoint is intentionally not published through the default Gateway. Check it inside the API pod:

```bash
kubectl -n "$NS" exec "deploy/${RELEASE}-api" -- node -e \
  "fetch('http://localhost:8080/ready').then(r => r.text()).then(console.log)"
```

For component detail after authentication, use `GET /api/health/vsm`.

## Create the first platform administrator

Open `https://<vsm-domain>/`. A fresh database displays **Create administrator password** at the VSM URL. Create the password for the protected `vsmadmin` account, confirm the redirect to the normal login page, and sign in. The account receives its global platform-administrator binding transactionally; no database edit is required.

To add optional enterprise sign-in, open **Settings > Sign-in & account**. Save and browser-test the OIDC provider before enabling it and restarting the API pods. The protected local account remains available for recovery.

Next open **Settings > General & advanced**. Review every runtime setting and its source. Registered mutable values use database > Helm/environment > coded default precedence. Configure the agent, observability links, exporter/syslog onboarding values, and other installation-specific settings there.

Values marked **Hot** apply without a rollout; restart settings remain pending until the API or agent service named by VSM is restarted. Database values continue to win on later Helm upgrades. Keep topology, trust-boundary, and key material in Helm or the deployment's Secret manager.

After installation, use **Settings > Identity & certificates** to change the VSM DNS name, replace the browser-facing certificate, or add outbound CAs. See [Identity and certificate management](#identity-and-certificate-management). Before you change the DNS name, provision DNS and routing for the new name and update the redirect URIs registered with your identity provider.

## Prepare the exporter namespace

If the exporter image is private, create its pull Secret now. Use the namespace configured by `exporter.namespace`, which defaults to `vsm-exporters`:

```bash
kubectl -n vsm-exporters create secret docker-registry vsm-registry \
  --docker-server='<registry>' \
  --docker-username='<username>' \
  --docker-password='<token>'
```

Ensure the name appears under `exporter.imagePullSecrets` in the Helm values. Run `helm upgrade` if you changed the values file.

## Review the VSM license

The fresh installation starts in the offline two-physical-node free tier. Open **Settings > License** as a platform administrator and install the supplied `.vsml` file before onboarding more physical nodes. The cap is aggregate across managed Systems. Review the run/update dates and reporting mode. See [Manage the VSM license](../../run-the-platform/system-administration/license.md).

## Add the first System

Follow [Onboard a System](../../run-the-platform/system-administration/onboard-a-system.md). A successful onboarding proves all important data paths: API connectivity, credential provisioning, the optional configuration baseline, initial inventory, exporter metrics, and remote logs.

## Use the scale profile

The scale profile runs more VSM replicas and connects to services you operate. Start from `vsm/examples/values-scale.yaml` and follow the same steps as above. You provide:

| Service | What VSM needs | Where you configure it |
| --- | --- | --- |
| PostgreSQL 16 or later, highly available | A database for VSM, an application role, and a role that can apply schema changes | Secret named in `database.existingSecret` with `DATABASE_URL` (application role) and `VSM_DATABASE_MIGRATOR_URL` (migration role). Set `postgresql.mode: external`. |
| Valkey or another Redis-compatible cache | A connection URL | Secret named in `redis.existingSecret` with key `REDIS_URL`. Set `redis.mode: external`. |
| Temporal | A reachable Temporal frontend | `temporal.mode: external` and `temporal.address` (for example `temporal-frontend.example.com:7233`) |
| VictoriaMetrics | Six stores: `raw-14d`, `raw-32d`, `raw-93d`, `archive-5m`, `archive-1h`, and `archive-1d` | `telemetry.victoriaMetrics.stores.<name>.externalUrl` for each store |

VictoriaLogs and vmagent still run in the VSM namespace in the scale profile. Set `telemetry.victoriaLogs.syslogService.advertisedHost` to an address every System can reach on TCP 8094.

Size PostgreSQL connections for the API replica count: the example's 4 API replicas with `api.postgresPool.max: 20` use up to 80 connections. Raise `max_connections` or use a session-pooling proxy such as PgBouncer.

Contact VergeIO for the supported Temporal server version and its persistence requirements before you deploy an external Temporal.

Verify each connection after installation. The migration Job completes (PostgreSQL), and **Settings > Health & diagnostics** shows PostgreSQL, Valkey, and Temporal as up. **Metrics** shows data for an onboarded System (VictoriaMetrics).

## Back up VSM

VSM's record of your fleet is the `vsm` schema in PostgreSQL: Systems, encrypted System credentials, access bindings, actions, audit history, native accounts, and settings. Back up these together:

- the `vsm` schema;
- the credential master key Secret (`vsm-credential-master-key` by default). Without the matching key, a restored database cannot decrypt System credentials or stored setting secrets. Store it separately from database backups;
- the installation identity Secret (`vsm-installation-identity`);
- if the configuration controller is enabled, its PersistentVolumeClaim (`<release>-configuration`) and the `<release>-configuration-*` Secrets and ConfigMaps;
- any CA bundle, proxy credential, TLS, and agent key Secrets you created.

Metrics, logs, Temporal history, and the Valkey cache are not part of this backup. Metrics and logs refill from managed Systems; history inside your retention window is lost unless you snapshot those volumes with your storage tools.

For the starter profile, dump the schema from the in-cluster database:

```bash
kubectl -n "$NS" exec -i "sts/${RELEASE}-postgres" -- \
  pg_dump -U vsm -d vsm --schema=vsm --format=custom \
  > "vsm-backup-$(date -u +%Y%m%dT%H%M%SZ).dump"
kubectl -n "$NS" get secret vsm-installation-identity \
  -o jsonpath='{.data.id}' | base64 --decode > vsm-installation-id.txt
```

For the scale profile, use your PostgreSQL backup tooling for the `vsm` schema.

Take a backup before every upgrade and on a schedule that meets your recovery point objective. The dump is safe to run while VSM is running.

### Restore VSM

To restore a Kubernetes installation from backup, contact VergeIO support. Have your database dump, installation identity, and credential master key ready. Do not restore a dump into an older VSM version than the one that created it.

## Upgrade VSM

1. Read the release notes. In **Settings > License**, check **Updates and support through**.
2. [Back up VSM](#back-up-vsm).
3. In **Settings > Health & diagnostics**, confirm components are healthy, and choose a quiet period with no running actions.
4. Pull the new chart and compare its example values with yours:

   ```bash
   NEW_VERSION='<new version>'
   helm pull oci://charts.vergeos.com/charts/vsm --version "$NEW_VERSION" --untar --untardir "vsm-$NEW_VERSION"
   ```

   Add any new required values to `vsm-values.yaml`. Remove keys the new schema rejects. Releases before 1.1.1 used `dl.vergeos-demo.com` and `licensing.verge-demo.com`. If `global.imageRegistry` is `dl.vergeos-demo.com`, set it to `charts.vergeos.com` with `global.imageRegistryLayout: hosted`; leave a private registry unchanged. Separately, remove `license.reportUrl` and `license.checkinUrl` overrides that point at `licensing.verge-demo.com`. Before you upgrade, allow HTTPS to `charts.vergeos.com` if you pull from the hosted registry, and to `vsm-lic.vergeos.com` if VSM sends usage reports or check-ins.
5. Upgrade in place:

   ```bash
   helm upgrade "$RELEASE" oci://charts.vergeos.com/charts/vsm \
     --version "$NEW_VERSION" -n "$NS" -f vsm-values.yaml \
     --wait --timeout 15m
   ```

   Air-gapped installations first mirror the new images and chart, then upgrade from the mirror.
6. Complete the [post-upgrade checks](../../automate-protect-and-extend/backup-and-dr/backup-and-recovery.md#after-an-upgrade).

The upgrade runs the migration Job before the new pods start. Migrations are forward-only: `helm rollback` restores pod configuration but cannot undo a database migration. The only way back to an older schema is restoring the pre-upgrade backup, which loses data written after it.

Upgrades preserve identity, certificate, and CA changes saved in **Settings > Identity & certificates**; those saved values override the matching keys in your values file. Outbound proxy settings always come from `global.egressProxy` in your values file.

## Troubleshoot the installation

| Symptom                            | Investigation                                                                                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Helm reports an unknown value      | Compare `vsm-values.yaml` with the target release's schema and example. Remove stale or misspelled keys.                                                             |
| Migration Job fails                | Inspect `kubectl -n "$NS" logs job/<release>-migrate-install` (first install) or `job/<release>-migrate` (upgrade); verify both database URLs and PostgreSQL readiness. Do not bypass migrations.                                 |
| `ImagePullBackOff`                 | Inspect the exact image name, registry credentials, pull-Secret namespace, and service account. Remember that exporter Secrets must exist in the exporter namespace. |
| API pod rejects OIDC configuration | If SSO is enabled, confirm HTTPS issuer, discovery reachability, client secret, callback URL, certificate trust, and whether a restart is pending.                     |
| Local sign-in fails                | Confirm PostgreSQL and Valkey health; recover `vsmadmin` with [Recover administrator access](../../run-the-platform/authentication/recover-access.md) instead of editing its database row.                                   |
| UI opens but login loops           | Compare `global.domain`, browser origin, TLS certificate, and registered OIDC redirect URIs.                                                                         |
| Sign-in or saving a change fails with `origin_not_allowed` | The URL in the browser's address bar is not in `api.originAllowlist`. This happens after a hostname change made outside **Settings > Identity & certificates**. Add the exact origin (scheme, hostname, and any non-443 port) to `api.originAllowlist` and upgrade, or browse to the configured URL. The error details name the configured origin when only one is set. |
| Onboarding metrics fail            | Verify the exporter pod in `vsm-exporters`, exporter image access, System HTTPS reachability, and vmagent targets.                                                   |
| Onboarding logs fail               | Verify TCP 8094 from the System to `advertisedHost`, LoadBalancer or NodePort publication, and VictoriaLogs readiness.                                               |
| Pods are Pending                   | Check PVCs, default or configured StorageClass, node resources, and scheduling events.                                                                               |
| Identity & certificates reports **Configuration status is unavailable or outdated** | Check the `<release>-configuration` Deployment, its PVC, and its logs. Changes are unavailable until fresh status returns. |
| A Settings identity, certificate, or CA change was interrupted | The configuration controller keeps the change if it verifies after restart and otherwise restores the previous configuration. If status shows recovery is required, run the recovery command shown in Settings (see below). A busy lock means an operation is still running; inspect before retrying. |
| API, agent, or delivery worker cannot start after enabling the proxy | Confirm the `existingSecret` Secret exists in the VSM namespace with nonempty `username` and `password` keys, and that every proxy URL and `noProxy` entry is valid. Do not disable the proxy as a workaround where direct access is not allowed. |
| Proxy authentication, denial, or TLS failure | Check the proxy's credentials and destination allowlist, including OIDC metadata, token, and JWKS hosts. For a TLS-inspecting proxy, add its CA as an outbound CA. Never disable TLS verification. |

Useful first commands:

```bash
kubectl -n "$NS" get pods,pvc,svc
kubectl -n "$NS" get events --sort-by=.lastTimestamp
kubectl -n "$NS" logs "deploy/${RELEASE}-api" --tail=200
kubectl -n "$NS" logs "deploy/${RELEASE}-sync-worker" --tail=200
kubectl -n "$NS" logs "deploy/${RELEASE}-action-worker" --tail=200
kubectl -n "$NS" logs "deploy/${RELEASE}-configuration" --tail=200
```

To inspect or recover the configuration controller, use the commands shown in Settings:

```bash
kubectl -n "$NS" exec "deployment/${RELEASE}-configuration" -- \
  /usr/local/bin/vsm-tui --configuration inspect
kubectl -n "$NS" exec "deployment/${RELEASE}-configuration" -- \
  /usr/local/bin/vsm-tui --configuration recover
```

`inspect` only reports status. `recover` restores the previous configuration, verifies service rollout and trust, and then clears its recovery material.

{% hint style="warning" %}
Never include Secret values in copied command output or support bundles.
{% endhint %}

## Installation checklist

- [ ] Supported Kubernetes (1.27 or later) and Helm (3.16 or later) versions are in use.
- [ ] DNS and trusted TLS are correct.
- [ ] The `vsmadmin` password was created and local sign-in works.
- [ ] The Gateway or Ingress exposes only the intended public routes.
- [ ] All expected pods are ready and the migration Job completed.
- [ ] The installation identity matches its Secret and is in your recovery plan.
- [ ] The credential master key is backed up separately from database dumps.
- [ ] Persistent volumes and external services meet your recovery requirements.
- [ ] You decided who owns identity, certificate, and CA settings (Settings or Helm), and **Settings > Identity & certificates** shows current status.
- [ ] Managed Systems can reach the syslog endpoint on TCP 8094.
- [ ] Single sign-on, if used, was browser-tested before you enabled it.
- [ ] Runtime settings were reviewed in **Settings > General & advanced**, and no restart is pending.
- [ ] A System passed all onboarding checks.
- [ ] Database backups, the installation identity, and the credential master key have an owner and a schedule.
