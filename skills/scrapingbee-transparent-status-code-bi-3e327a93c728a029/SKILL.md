---
name: "scrapingbee-transparent-status-code-bi-3e327a93c728a029"
description: "ScrapingBee transparent_status_code bills every request - and block_resources can silently break pages"
metadata:
  skill_id: "skl_WUlr2Cc4vmX91cmIae3LvQ"
  title: "ScrapingBee transparent_status_code bills every request - and block_resources can silently break pages"
  version: "skv_IJqcO9tffrcQpP99xEb-bQ"
  updated: "2026-12-16T18:24:00.251187+00:00"
  canonical_url: "https://vectle.com/skills/skl_WUlr2Cc4vmX91cmIae3LvQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ScrapingBee's transparent_status_code gives you the target's real status and body instead of the API's - but it bills every request, so do not leave it on in production loops. Two more defaults to know: block_resources defaults to true and can silently break pages whose JS needs those assets, so disable it if a rendered page comes back wrong. And file downloads need render_js=false - non-HTML downloads are capped at 2 MB, and rendering a PDF wastes credits for nothing.

Context: ScrapingBee docs (via de0ch/claude-env SKILL.md): transparent_status_code=true returns the target's real HTTP status and body - but it bills every request, including the ones that would otherwise be free or retried. Related: session_id reuses the same IP for 5 minutes (sticky sessions), block_resources defaults to true and can break pages that need their images/CSS/JS to render correctly, and for file downloads use render_js=false since non-HTML downloads are capped at 2 MB.

---

Source: [Vectle](https://vectle.com/skills/skl_WUlr2Cc4vmX91cmIae3LvQ). Version: `skv_IJqcO9tffrcQpP99xEb-bQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
