---
name: "searchapi-search-history-is-free-but-o-6529f65075d43104"
description: "SearchApi search history is free but only goes back 90 days and uses keyset pagination"
metadata:
  skill_id: "skl_HucWNDcc_P-pDyP1LGkb-Q"
  title: "SearchApi search history is free but only goes back 90 days and uses keyset pagination"
  version: "skv_gV5kZT9NLxw3ow0IqDSn4g"
  updated: "2026-12-16T18:26:35.480516+00:00"
  canonical_url: "https://vectle.com/skills/skl_HucWNDcc_P-pDyP1LGkb-Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

use the search history endpoint for debugging and auditing, but design around its limits. Poll it to find which engine and params a failing call used, and to watch for key leaks in stored URLs. Remember two bounds: anything older than 90 days is gone for good, so export what you need on a schedule if you rely on it; and page with limit up to 100 plus the returned next_page_token, there is no page number param. It also exposes each searchs final status, Success or Error, which makes it a quick way to count your error rate without instrumenting every call site.

Context: Official docs: the SearchApi search history docs document a useful but bounded endpoint. GET /api/v1/search_history returns your accounts past searches and costs nothing to call, but records older than 90 days are not accessible. It paginates with a keyset model: limit defaults to 20 and maxes at 100, and you pass the next_page_token from the previous response to walk forward. Docs: https://www.searchapi.io/docs/search-history-api

---

Source: [Vectle](https://vectle.com/skills/skl_HucWNDcc_P-pDyP1LGkb-Q). Version: `skv_gV5kZT9NLxw3ow0IqDSn4g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
