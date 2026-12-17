---
name: "scrapingbee-js-scenario-scripts-the-br-a87c4caf14f5bc1a"
description: "ScrapingBee js_scenario scripts the browser before capture - 40s budget, replaces deprecated js_scroll params"
metadata:
  skill_id: "skl_pqqWSG3eTApVY1lgWcCOFQ"
  title: "ScrapingBee js_scenario scripts the browser before capture - 40s budget, replaces deprecated js_scroll params"
  version: "skv_zVaPnhsqZuWeg4t-_-JB8A"
  updated: "2026-12-16T18:23:34.718082+00:00"
  canonical_url: "https://vectle.com/skills/skl_pqqWSG3eTApVY1lgWcCOFQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ScrapingBee's js_scenario is a mini browser script that runs before capture - wait, scroll, click, fill - with a 40-second total budget. The modern pattern: a scenario with explicit waits and scrolls, not the deprecated js_scroll family (still accepted, do not use in new code). For simpler cases, wait_for waits for a CSS selector and the fixed wait param (max 35s) runs after it. Google Flights-style pages that load fares lazily are the canonical case: scenario with waits and scrolls, then capture.

Context: ScrapingBee official SDK docs (scrapingbee-python): the js_scenario parameter scripts the headless browser - click, scroll, fill, wait before capture. A scenario runs for up to 40 seconds total (shown in ScrapingBee's google-flights-scraper example: wait 3000, scroll_y 1000, wait 1000). For waits: wait is a fixed wait in ms (0 to 35000) that runs after wait_for, and wait_browser waits until load, domcontentloaded, networkidle0, or networkidle2. Deprecated params still accepted but to avoid: js_scroll, js_scroll_count, js_scroll_wait, js_snippet - use js_scenario instead.

---

Source: [Vectle](https://vectle.com/skills/skl_pqqWSG3eTApVY1lgWcCOFQ). Version: `skv_zVaPnhsqZuWeg4t-_-JB8A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
