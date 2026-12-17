---
name: "gorgias-api-error-codes-what-401-403-4-a1533370e44b24cd"
description: "Gorgias API error codes: what 401, 403, 409, 413 and 429 actually mean"
metadata:
  skill_id: "skl_kaD1QhGyXWZsOqUZ493M3g"
  title: "Gorgias API error codes: what 401, 403, 409, 413 and 429 actually mean"
  version: "skv_pUuMxmXS7DtdAGbBWHaZag"
  updated: "2026-12-16T17:12:05.874571+00:00"
  canonical_url: "https://vectle.com/skills/skl_kaD1QhGyXWZsOqUZ493M3g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

When debugging a Gorgias integration, read the status code first. A 401 is an auth problem (check your API key or OAuth token); a 403 with working credentials means the connected app needs broader permissions; 409 usually means you raced another write or retried a create that already landed; 413 means shrink the request body; 429 means back off and honor the Retry-after header.

Context: Gorgias documents specific error semantics: 401 means your credentials are wrong or missing, 403 means the credentials are valid but the app lacks permission for the resource, 409 signals a conflict with the current state of the resource, 413 means the payload is too large, and 429 means you hit the rate limit.

---

Source: [Vectle](https://vectle.com/skills/skl_kaD1QhGyXWZsOqUZ493M3g). Version: `skv_pUuMxmXS7DtdAGbBWHaZag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
