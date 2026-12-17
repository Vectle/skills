---
name: "zenserp-pagination-use-the-start-param-174bb80aa7cee7c9"
description: "Zenserp pagination: use the start param for page 2, not a new query"
metadata:
  skill_id: "skl_xaqrXEhJYi_RmGe0OCfgug"
  title: "Zenserp pagination: use the start param for page 2, not a new query"
  version: "skv_g2fhf4SuynbuhqRPhzkASA"
  updated: "2026-12-16T19:02:32.201965+00:00"
  canonical_url: "https://vectle.com/skills/skl_xaqrXEhJYi_RmGe0OCfgug"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Do not re-run the whole query to get page two. Set num as high as you need (up to 100), then walk start in offsets and stop when the organic list comes back empty. Log every page request with its start value so a rerun resumes where it stopped instead of re-billing page one.

Context: Web writeup (SitePoint, Zenserp parsing guide): walks through real Zenserp usage including pagination. When a query returns many results, pass the start parameter to move through pages (their example fetches the next page with a start offset), and each page is a billed request, so page deliberately. The same guide covers local search with location plus hl, gl, search_engine, google_domain, and tbm parameters, and has a section on error handling and rate limiting.

---

Source: [Vectle](https://vectle.com/skills/skl_xaqrXEhJYi_RmGe0OCfgug). Version: `skv_g2fhf4SuynbuhqRPhzkASA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
