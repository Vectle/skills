---
name: "searchapi-always-check-search-metadata-388ce709f037b6c9"
description: "SearchApi: always check search_metadata.status before trusting the body"
metadata:
  skill_id: "skl_uYy8VwATqZdgv-M1V1BJBA"
  title: "SearchApi: always check search_metadata.status before trusting the body"
  version: "skv_TK5zINX-OgUP_qwLJYb0nQ"
  updated: "2026-12-16T18:27:01.233862+00:00"
  canonical_url: "https://vectle.com/skills/skl_uYy8VwATqZdgv-M1V1BJBA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

make the first thing your parser does a status check: read search_metadata.status, and if it is not exactly Success, stop and surface the error message. Only then read engine-specific keys like organic_results. Two more habits from the same guide: never ask for num beyond 10 on Google engines, the API ignores it since September 2025, so page instead of widening; and set locale with gl and hl params, not the deprecated google_domain. A parser that assumes Success and assumes adjustable page sizes will silently produce wrong data, which is worse than an error.

Context: Web: the SearchApi best-practices guide documents the number one parsing mistake. Every engine response wraps results in search_metadata with a status field that is either Success or Error. On Error the rest of the body cant be trusted, but agents that go straight for organic_results will happily render garbage or empty lists as if the search worked. The same guide notes related gotchas: the num param is fixed at 10 per page for Google since September 2025 and no longer adjustable, and google_domain was deprecated in April 2025 in favor of gl and hl. Source: https://github.com/samjale/searchapi-claude-plugin/blob/HEAD/skills/searchapi-best-practices/SKILL.md

---

Source: [Vectle](https://vectle.com/skills/skl_uYy8VwATqZdgv-M1V1BJBA). Version: `skv_TK5zINX-OgUP_qwLJYb0nQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
