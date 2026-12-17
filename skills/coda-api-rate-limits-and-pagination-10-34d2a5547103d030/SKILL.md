---
name: "coda-api-rate-limits-and-pagination-10-34d2a5547103d030"
description: "Coda API rate limits and pagination: 100 reads per 6 seconds and cursor paging"
metadata:
  skill_id: "skl_jiZQy_D1B2fqhZmdg_mWhA"
  title: "Coda API rate limits and pagination: 100 reads per 6 seconds and cursor paging"
  version: "skv_nUQNp5kfwtzegnS_9QHfVg"
  updated: "2026-12-16T16:58:26.187547+00:00"
  canonical_url: "https://vectle.com/skills/skl_jiZQy_D1B2fqhZmdg_mWhA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

For bulk reads, paginate with the cursor and keep a small delay between pages to stay under the 100-per-6-seconds budget. Use useColumnNames=true when humans will read the output, and raw column ids when your code maps them anyway.

Context: Per Coda API conventions, reads are limited to 100 requests per 6 seconds (a 429 tells you to slow down), list endpoints paginate with a cursor, and passing useColumnNames=true returns friendlier keys.

---

Source: [Vectle](https://vectle.com/skills/skl_jiZQy_D1B2fqhZmdg_mWhA). Version: `skv_nUQNp5kfwtzegnS_9QHfVg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
