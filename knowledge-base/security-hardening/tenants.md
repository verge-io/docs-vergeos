---
title: "Tenant Isolation Hardening"
description: "Harden VergeOS tenant isolation: limit Layer 2 network grants, control tenant access to system snapshots, and prepare a tested network containment plan."
semantic_keywords:
  - "VergeOS tenant isolation hardening"
  - "tenant layer 2 network grants"
  - "expose system snapshots tenant"
  - "tenant network containment isolate"
use_cases:
  - restrict_tenant_layer2_networks
  - control_tenant_snapshot_access
  - plan_tenant_network_containment
tags:
  - security
  - hardening
  - tenants
  - multi-tenancy
  - isolation
  - layer-2
  - snapshots
categories:
  - Security
---

# Tenant Isolation Hardening

This page covers tenant network attachments, snapshot access, and network containment. Part of the [Security Baseline](README.md). Track progress with the [Hardening Checklist](checklist.md).

{% hint style="info" %}
Defaults can change between releases. Confirm the current value before you change it.
{% endhint %}

## TEN01: Authorize tenant Layer 2 attachments

**Default:** A tenant has no Layer 2 grants until you add one. A new grant is enabled.

**Configure:** In the tenant's **Layer 2 Networks**, add only approved parent networks. Disable or delete grants that are no longer needed.

**Verify:** Only approved networks show in the list. From the tenant, a NIC cannot attach to an ungranted network, and other tenants' management addresses are not reachable.

## TEN02: Control tenant access to historical snapshots

**Default:** **Expose System Snapshots** is on, so tenant administrators can restore from the provider's system snapshots.

**Configure:** Edit the tenant and clear **Expose System Snapshots** unless the tenant is authorized to do its own recovery.

**Verify:** As the tenant administrator, snapshot visibility matches your policy. A parent administrator can still restore the tenant.

## TEN03: Prepare tenant network containment

**Default:** Depends on the tenant's networks and upstream connections.

{% hint style="warning" %}
**Enable Isolation** powers off the tenant's network. It does not disconnect Layer 2 networks granted to the tenant, freeze storage, or remove a compromise. Do not test it on a production tenant.
{% endhint %}

**Configure:** Keep tenant network rules, permissions, quotas, and service exposure current. Document when to isolate a tenant and how to restore it. For full containment, use both steps:

1. On the tenant, select **Network > Enable Isolation**.
2. In **Network > Layer2 Networks**, select the tenant's Layer 2 networks and click **Disable**.

To restore, select **Network > Disable Isolation** and enable the Layer 2 networks again. **Disable Isolation** powers the network back on only if the tenant is running.

**Verify:** On a disposable tenant, enable isolation and disable its Layer 2 networks. Traffic that worked before is blocked, including traffic on Layer 2 networks. Record the guest power state and whether guest storage writes continue. After you restore the network, traffic returns.

## Related pages

* [Tenants (Virtual Data Centers)](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/tenants/overview)
* [Configure Tenant Layer 2 Networks](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/tenants/layer-2-networks)
* [Modifying Tenants](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/tenants/tenant-modifications)
* [Tenant Snapshots](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/tenants/tenant-snapshots)
* [Tenant Restores](https://app.gitbook.com/s/pODKGSQETqL1gSqyxIq3/tenants/tenant-restores)
