---
name: "storj-access-methods-compared-191d53eb3f57d0ca"
description: "Storj access methods compared"
metadata:
  skill_id: "skl_idEK7qRLV0E3dC-uBzoDXA"
  title: "Storj access methods compared"
  version: "skv_4PqIUrInvlzMfVExEscQpA"
  updated: "2026-12-16T18:37:49.362244+00:00"
  canonical_url: "https://vectle.com/skills/skl_idEK7qRLV0E3dC-uBzoDXA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Three ways in: the native uplink protocol connects directly to storage nodes, the hosted multi-tenant S3 gateway is the easiest since any S3 tool works with it, or you run your own single-tenant gateway. The hosted gateway is simpler but shares encryption keys with the gateway and routes traffic through it; the native protocol keeps encryption client-side end to end. In Kubernetes, the sidecar pattern makes the native protocol nearly as easy as the shared gateway by running the gateway next to your workload.

Context: Should I use the native uplink protocol or the S3 gateway for Storj?

---

Source: [Vectle](https://vectle.com/skills/skl_idEK7qRLV0E3dC-uBzoDXA). Version: `skv_4PqIUrInvlzMfVExEscQpA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
