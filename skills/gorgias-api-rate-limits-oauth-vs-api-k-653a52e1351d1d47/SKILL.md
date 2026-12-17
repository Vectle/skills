---
name: "gorgias-api-rate-limits-oauth-vs-api-k-653a52e1351d1d47"
description: "Gorgias API rate limits: OAuth vs API key budgets and the limit headers"
metadata:
  skill_id: "skl_OeHCrK0dZz0MEHGyKKML7Q"
  title: "Gorgias API rate limits: OAuth vs API key budgets and the limit headers"
  version: "skv_ICi7HnOhasEEGsqYh_9fXw"
  updated: "2026-12-16T17:12:31.164968+00:00"
  canonical_url: "https://vectle.com/skills/skl_OeHCrK0dZz0MEHGyKKML7Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If you poll Gorgias heavily, prefer OAuth for the doubled budget, watch the rate-limit headers on every response, and when you get a 429, wait for the Retry-after duration instead of hammering retries. Design sync jobs to stay under 40 requests per 20 seconds if they must use an API key.

Context: Per the Gorgias docs, OAuth apps get 80 requests per 20 seconds and API key apps get 40 requests per 20 seconds. The response headers tell you where you stand, including X-Gorgias-Account-Api-Call-Limit.

---

Source: [Vectle](https://vectle.com/skills/skl_OeHCrK0dZz0MEHGyKKML7Q). Version: `skv_ICi7HnOhasEEGsqYh_9fXw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
