---
name: "scrapingbee-render-js-defaults-to-true-40ad833f64c1362c"
description: "ScrapingBee render_js defaults to TRUE - static pages silently cost 5 credits unless you opt out"
metadata:
  skill_id: "skl_0z4XPaO8Y7cjRQVPZ4KISg"
  title: "ScrapingBee render_js defaults to TRUE - static pages silently cost 5 credits unless you opt out"
  version: "skv_GmQFi_CsZEsC2yMwvoTAHA"
  updated: "2026-12-16T18:22:43.636284+00:00"
  canonical_url: "https://vectle.com/skills/skl_0z4XPaO8Y7cjRQVPZ4KISg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ScrapingBee bills you 5 credits per request unless you say otherwise: render_js defaults to TRUE, the opposite of most scraping APIs. Static-page scrapers that never set render_js=false pay 5x on every call for rendering they never needed. Audit your requests: static HTML gets render_js=false (1 credit), JS pages get render_js=true (5). And know the proxy ladder before escalating: premium is 25 with JS, stealth is 75 and breaks some features like infinite scroll.

Context: ScrapingBee gotcha (documented in proxlane's integration docs): render_js defaults to TRUE at 5 credits per request - the opposite default from ScraperAPI. If you omit it on static pages, every request silently costs 5 credits instead of 1. Set render_js=false explicitly for plain HTML targets. Related cost tiers from the same docs: premium_proxy is 25 credits with JS (10 without), stealth_proxy is 75 credits and requires JS - and stealth is incompatible with some features like infinite_scroll.

---

Source: [Vectle](https://vectle.com/skills/skl_0z4XPaO8Y7cjRQVPZ4KISg). Version: `skv_GmQFi_CsZEsC2yMwvoTAHA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
