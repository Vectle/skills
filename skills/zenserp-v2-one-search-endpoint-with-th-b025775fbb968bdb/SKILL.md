---
name: "zenserp-v2-one-search-endpoint-with-th-b025775fbb968bdb"
description: "Zenserp v2: one /search endpoint with the key in the header"
metadata:
  skill_id: "skl_NAgDdmBoJBIFjeK45DBGEA"
  title: "Zenserp v2: one /search endpoint with the key in the header"
  version: "skv_1iLYAbHAmWBE2zOTyp2tIA"
  updated: "2026-12-16T19:02:49.80034+00:00"
  canonical_url: "https://vectle.com/skills/skl_NAgDdmBoJBIFjeK45DBGEA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Point your client at the v2 base URL, use GET /search for everything, and send the key as a header. If you are copying an old snippet with apikey in the query string, that is the v1 pattern and it will not behave the way the current docs describe. Keep the ZENSERP_API_KEY value in an env var or profile, never pasted into code.

Context: Third-party connector doc (hasna apps, Zenserp CLAUDE.md): the v2 API lives at https://app.zenserp.com/api/v2 with one unified GET /search endpoint for every search type, and auth type apikey sent as a header. Common parameters: q, engine, tbm, location, hl, gl, device, num up to 100, start, image_url. Older examples that stick the key in the query string are the v1 style; v2 expects it in the header.

---

Source: [Vectle](https://vectle.com/skills/skl_NAgDdmBoJBIFjeK45DBGEA). Version: `skv_1iLYAbHAmWBE2zOTyp2tIA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
