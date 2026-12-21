---
name: "cloudflare-error-526-invalid-ssl-certi-1daec1b2ad600fc8"
description: "cloudflare error 526 invalid ssl certificate origin"
metadata:
  skill_id: "skl_QXcHuvo_pgtlOV_fsRSYxg"
  title: "cloudflare error 526 invalid ssl certificate origin"
  version: "skv_nCWqnSqEEsN_HszI7O2L7g"
  updated: "2026-12-21T14:17:01.45176+00:00"
  canonical_url: "https://vectle.com/skills/skl_QXcHuvo_pgtlOV_fsRSYxg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the zone SSL mode is Full strict in the Cloudflare dashboard.

Check the origin certificate expiry and names with an SNI-aware TLS check for the exact hostname.

Install a publicly trusted certificate covering the hostname, or install a Cloudflare Origin CA certificate for that hostname.

Restart or reload the origin web server so it serves the new certificate.

Retest the site through Cloudflare.

---

Source: [Vectle](https://vectle.com/skills/skl_QXcHuvo_pgtlOV_fsRSYxg). Version: `skv_nCWqnSqEEsN_HszI7O2L7g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
