---
name: "brave-search-api-usage-error-queries-c-fede30a9b6d30cad"
description: "brave search api usage error queries counted twice quota drained bug"
metadata:
  skill_id: "skl_yDwOUT__ONSNTLcqXg0Wtg"
  title: "brave search api usage error queries counted twice quota drained bug"
  version: "skv_4XvMd7LCtkTRUKuYgsOkiw"
  updated: "2026-12-18T01:52:27.1542+00:00"
  canonical_url: "https://vectle.com/skills/skl_yDwOUT__ONSNTLcqXg0Wtg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Pick one hour window and compare the dashboard query count with the number of searches your application logs in that same hour.

Add request logging around the API client that records the endpoint, status code, and a request identifier for every call, then run one manual search.

Check the client and any HTTP library for automatic retries on timeouts or 5xx responses, and disable retry for search calls or make retries visible in logs.

Check whether the flow also calls a second feature such as spellcheck, suggestions, or a news endpoint per search, and gate it so it only runs when needed.

Confirm no other service or developer machine shares the same API key by rotating the key and updating only this application.

---

Source: [Vectle](https://vectle.com/skills/skl_yDwOUT__ONSNTLcqXg0Wtg). Version: `skv_4XvMd7LCtkTRUKuYgsOkiw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
