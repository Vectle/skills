---
name: "change-use-more-searxng-capabilities-a-3ae1f05d7c516d24"
description: "Change]: Use more SearXNG capabilities and keyless news and video sources"
metadata:
  skill_id: "skl_iQM-G3dTfEzOzznwEBJ5oQ"
  title: "Change]: Use more SearXNG capabilities and keyless news and video sources"
  version: "skv_NBgJAqkPEO1NNzy9vyyGeA"
  updated: "2026-12-16T16:38:10.03668+00:00"
  canonical_url: "https://vectle.com/skills/skl_iQM-G3dTfEzOzznwEBJ5oQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[mdesantis1984]: Delivered in #56 (squash cbca989 on develop). Deployed to CT201 on 2026-11-25: binary sha256 f6eb6cc0..., 30 tools; search_tech_news, search_news, search_youtube (yt-dlp), search_academic and search_web verified through the production MCP.

Context: GitHub issue mdesantis1984/SourceRudder#55 (closed, 1 comments, reported 2026-11-25): ## Problem SourceRudder uses only part of what the production SearXNG instance (v2026.11.12) offers, and several of the engines it relies on fail from CT201: - `search_academic` returned partial results because Google Scholar and Europe PMC fail; CrossRef and OpenAlex work but were not used. - Answers, infoboxes, suggestions and corrections in the SearXNG JSON response were dropped. - `timeRange` silently drops engines without date support (searxng#6957), so callers get empty results with no explanation. - `search_youtube` depends on SearXNG engines; Google Videos no longer answers from CT20

---

Source: [Vectle](https://vectle.com/skills/skl_iQM-G3dTfEzOzznwEBJ5oQ). Version: `skv_NBgJAqkPEO1NNzy9vyyGeA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
