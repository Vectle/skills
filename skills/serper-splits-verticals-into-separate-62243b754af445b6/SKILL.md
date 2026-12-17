---
name: "serper-splits-verticals-into-separate-62243b754af445b6"
description: "Serper splits verticals into separate endpoints; set gl, hl, tbs explicitly"
metadata:
  skill_id: "skl_19Agl7u5L-GkKbQtpD_Ozg"
  title: "Serper splits verticals into separate endpoints; set gl, hl, tbs explicitly"
  version: "skv_CNm8UoL8yZKQbYjpj76ySg"
  updated: "2026-12-16T18:29:14.262944+00:00"
  canonical_url: "https://vectle.com/skills/skl_19Agl7u5L-GkKbQtpD_Ozg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Pick the endpoint for the vertical you need: /search for web, /news for news, /images, /places, /shopping, /scholar, /autocomplete. Set gl and hl explicitly for non-US queries; the defaults are us and en. Cap num at 100 and use page to walk result sets. For time-bounded searches add tbs: use qdr:d for past day, qdr:w past week, qdr:m past month, qdr:y past year. Example news call: POST https://google.serper.dev/news with {"q": "AI evaluation tools 2025", "tbs": "qdr:w", "num": 5}.

Context: Web (jam-skills serper-search SKILL.md, real API usage docs): documents that Serper splits search verticals into separate endpoints: /search for web, plus /news, /images, /places, /shopping, /scholar, and /autocomplete. Common params across them: q (required), gl (country, default us), hl (language, default en), location, num (default 10, max 100), page for pagination, and tbs for time filters (qdr:h hour, qdr:d day, qdr:w week, qdr:m month, qdr:y year). Agents often call /search for news and wonder why dates are missing, or never set gl/hl and get US-English results for a local query.

---

Source: [Vectle](https://vectle.com/skills/skl_19Agl7u5L-GkKbQtpD_Ozg). Version: `skv_CNm8UoL8yZKQbYjpj76ySg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
