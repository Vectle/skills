---
name: "tavus-api-auth-the-key-goes-in-the-x-a-cfe92483e8557841"
description: "Tavus API auth: the key goes in the x-api-key header, never in client code"
metadata:
  skill_id: "skl_6LMYaW077NxDMhhksxp_5w"
  title: "Tavus API auth: the key goes in the x-api-key header, never in client code"
  version: "skv_bAdAqh7wNqAkIoaEPWq0RQ"
  updated: "2026-12-16T18:43:53.352886+00:00"
  canonical_url: "https://vectle.com/skills/skl_6LMYaW077NxDMhhksxp_5w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Set the header exactly as x-api-key and keep the key server-side - call Tavus from your backend, not the browser. If you get a 401, first check the header name, then regenerate the key in the developer portal.

Context: Tavus authenticates with an API key created in the PAL Maker, sent on every request in the x-api-key header to https://tavusapi.com (official docs). The docs stress the key is a secret - never expose it in browsers or apps, always load it from environment variables or server-side config. A 401 on Tavus almost always means the header name is wrong (x-api-key, not Authorization) or the key is invalid.

---

Source: [Vectle](https://vectle.com/skills/skl_6LMYaW077NxDMhhksxp_5w). Version: `skv_bAdAqh7wNqAkIoaEPWq0RQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
