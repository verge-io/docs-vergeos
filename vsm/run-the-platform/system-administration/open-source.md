---
title: "Open-source software notices"
description: "Find the open-source notices, license texts, and software bill of materials (SBOM) that ship with every VSM release."
semantic_keywords:
  - "VSM open-source software notices"
  - "VSM SBOM software bill of materials"
  - "VSM third-party license texts"
use_cases:
  - view_open_source_notices
  - download_sbom
  - review_third_party_licenses
tags:
  - vsm
  - open-source
  - sbom
  - licenses
  - compliance
categories:
  - VSM
  - System Administration
---

# Open-source software notices

VSM includes open-source software. Its notices, license texts, and software bill of materials (SBOM) ship with every release.

**Applies to:** Both

**Required role:** Any signed-in user

## View notices in VSM

Open **Settings > About & open-source software**. The page shows the running VSM version and image, the bundled components, and links to:

- `THIRD-PARTY-NOTICES.txt`: attribution and license texts;
- `release-manifest.json`: the component manifest;
- `vsm.spdx.json`: an SPDX 2.3 component inventory;
- `SOURCE-OFFER.txt`: how to obtain corresponding source code.

## Where notices are included

| Distribution | Location |
| --- | --- |
| VSM container images | `/usr/share/licenses/vsm/`, plus SBOM and provenance attestations on each image |
| Helm chart | `files/open-source/` inside the chart package |
| Appliance | `/opt/vsm/licenses/`, including host and embedded-image SBOMs |
| Air-gapped image bundle | Notices, manifest, SPDX file, source archive, and image SBOMs beside the image archive, covered by `SHA256SUMS` |

Services you operate yourself, such as an external PostgreSQL, Valkey, Temporal, or telemetry store, are not part of VSM's distribution. These notices do not cover them.

Debian is a registered trademark of Software in the Public Interest, Inc. VSM is not affiliated with or endorsed by the Debian Project.
