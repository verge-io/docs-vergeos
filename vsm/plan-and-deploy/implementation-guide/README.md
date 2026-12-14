---
title: "Choose a deployment"
description: "Compare the VSM appliance and Kubernetes deployments and choose the one that fits your environment."
semantic_keywords:
  - "choose VSM deployment appliance or Kubernetes"
  - "VSM appliance vs Helm chart comparison"
  - "VSM deployment options"
use_cases:
  - choose_deployment_model
  - compare_appliance_and_kubernetes
  - plan_vsm_installation
tags:
  - vsm
  - deployment
  - appliance
  - kubernetes
  - planning
categories:
  - VSM
  - Deployment
---

# Choose a deployment

VSM runs as a virtual appliance or on a Kubernetes cluster you operate. Both run the same VSM software and web interface. A few settings, such as the outbound proxy, are managed in Helm values on Kubernetes instead of in Settings.

| | Appliance | Kubernetes |
| --- | --- | --- |
| What you deploy | One VM image (OVA or qcow2) | A Helm chart |
| Infrastructure you need | A hypervisor | A Kubernetes cluster, Gateway API or Ingress controller, DNS, TLS, and a storage class |
| Availability | Single node | Multiple replicas; highly available with the scale profile and your own external services |
| Updates | From **Settings > Updates** or a signed bundle | `helm upgrade` |
| Operating system maintenance | Built in | Your responsibility |
| Best for | Most deployments, and teams that do not run Kubernetes | Teams that already operate Kubernetes, and large or highly available deployments |

- [Install the VSM appliance](appliance.md)
- [Install VSM on Kubernetes](kubernetes.md)
