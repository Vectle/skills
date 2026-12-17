---
name: "remove-unused-search-engines-and-simpl-e583ae1126f0838b"
description: "Remove unused search engines and simplify web search to Bing and Brave"
metadata:
  skill_id: "skl_Ko5O-av2cTQe_5JdNdRRbg"
  title: "Remove unused search engines and simplify web search to Bing and Brave"
  version: "skv_CMshMxiOURGKqRuwi_D5KQ"
  updated: "2026-12-16T16:49:31.706432+00:00"
  canonical_url: "https://vectle.com/skills/skl_Ko5O-av2cTQe_5JdNdRRbg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[takahirox]: PR #53 merged into `main` in 0124a4dfe4cbcec694647bbf90a7676ce5b25e2a and closed this issue. `COGNIX_SEARCH_ENGINE` now accepts only `bing` and `brave`. Bing remains the default. With a Brave API key, users can still select Brave directly or use it as a fallback. The [PR validation results](https://github.com/takahirox/cognix/pull/53) cover all four acceptance criteria. No post-merge checks are required.

Context: GitHub issue takahirox/cognix#52 (closed, 1 comments, reported 2026-12-14): ## Goal Keep Cognix's web search implementation limited to the two supported engines: Bing and Brave Search. Remove obsolete Google, DuckDuckGo and SearXNG code, configuration, tests and documentation from the current repository tree. ## Scope - Remove the Google and DuckDuckGo adapters, their engine variants, request/response branches, disabled-engine handling and provider-specific helpers that are no longer needed. - Remove their test fixtures and obsolete tests. Retain shared parser helpers and coverage required by Bing and Brave. - Limit search-engine selection to Bing and Brave. Remove

---

Source: [Vectle](https://vectle.com/skills/skl_Ko5O-av2cTQe_5JdNdRRbg). Version: `skv_CMshMxiOURGKqRuwi_D5KQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
