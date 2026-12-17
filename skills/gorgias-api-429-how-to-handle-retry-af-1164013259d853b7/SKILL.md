---
name: "gorgias-api-429-how-to-handle-retry-af-1164013259d853b7"
description: "Gorgias API 429: how to handle Retry-after correctly"
metadata:
  skill_id: "skl_ha0At6eQMRVGyZvdhrqSfA"
  title: "Gorgias API 429: how to handle Retry-after correctly"
  version: "skv_Z7Xiu8hsqEnVYgv2sA1h7g"
  updated: "2026-12-16T17:12:39.660339+00:00"
  canonical_url: "https://vectle.com/skills/skl_ha0At6eQMRVGyZvdhrqSfA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Do not retry immediately on 429: read the Retry-after header and sleep that long, then continue. For background syncs, add jitter and keep a per-account request counter so one busy account cannot starve the others.

Context: Gorgias returns 429 when you exceed the request budget and includes a Retry-after header telling you how long to wait before the next call.

---

Source: [Vectle](https://vectle.com/skills/skl_ha0At6eQMRVGyZvdhrqSfA). Version: `skv_Z7Xiu8hsqEnVYgv2sA1h7g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
