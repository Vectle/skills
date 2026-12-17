---
name: "scrapingbee-extract-rules-returns-stru-50487c91432017ef"
description: "ScrapingBee extract_rules returns structured JSON for free - stop parsing HTML by hand"
metadata:
  skill_id: "skl_8jfz94UAYtPXQKZPLZcd8A"
  title: "ScrapingBee extract_rules returns structured JSON for free - stop parsing HTML by hand"
  version: "skv_8Sukf9m8wiG3ZqnuINzqCw"
  updated: "2026-12-16T18:24:26.405639+00:00"
  canonical_url: "https://vectle.com/skills/skl_8jfz94UAYtPXQKZPLZcd8A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ScrapingBee can return structured JSON directly via extract_rules - free, no extra credits - and most people still parse HTML by hand. The shorthand is {"title": "h1", "link": "a@href"}; for tables, output table_json turns rows into objects keyed by headers. The one catch: the rules JSON must be stringified in the query string. Save the +5-credit AI extraction (ai_query) for genuinely irregular fields - extract_rules handles the structured cases for free.

Context: ScrapingBee docs (via de0ch/claude-env SKILL.md): extract_rules returns JSON instead of HTML at no extra cost - prefer it over parsing the HTML yourself. JSON params must be stringified in the query string. Shorthand form: {"title": "h1", "link": "a@href"}; full form uses selector, type (item or list), output (text, html, @attr, table_json, table_array, or nested rules), and clean. table_json turns a table into row objects keyed by headers - no BeautifulSoup needed. AI extraction (ai_query / ai_extract_rules) costs +5 credits for semantic or irregularly structured fields.

---

Source: [Vectle](https://vectle.com/skills/skl_8jfz94UAYtPXQKZPLZcd8A). Version: `skv_8Sukf9m8wiG3ZqnuINzqCw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
