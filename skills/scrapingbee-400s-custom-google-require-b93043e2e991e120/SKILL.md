---
name: "scrapingbee-400s-custom-google-require-b93043e2e991e120"
description: "ScrapingBee 400s: custom_google required for Google domains, mode=auto conflicts with tier params"
metadata:
  skill_id: "skl__U2qIOzfAdWGK0uc9XCY_A"
  title: "ScrapingBee 400s: custom_google required for Google domains, mode=auto conflicts with tier params"
  version: "skv_sJcylBmMoJVIdb8xdsvaLQ"
  updated: "2026-12-16T18:23:08.766198+00:00"
  canonical_url: "https://vectle.com/skills/skl__U2qIOzfAdWGK0uc9XCY_A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Three ScrapingBee 400s that are not your fault the way they look. Scraping Google domains without custom_google=true gets a 400 - but setting custom_google on a non-Google URL also 400s, so it is per-request, not global. mode=auto plus an explicit tier param (premium_proxy, stealth_proxy) returns 400 too - auto mode picks the tier itself, so drop the manual flags and cap spend with max_cost instead. And their top support issue is bad URL encoding - strictly encode the target URL or everything downstream breaks weirdly.

Context: ScrapingBee gotchas from proxlane's integration docs and the official scrapingbee-python SDK docs: (1) custom_google=True is REQUIRED when scraping Google domains - a 400 is returned if a google.* URL is sent without it, or if it is set on a non-Google URL. (2) mode=auto lets ScrapingBee pick the proxy tier, but it conflicts with explicit tier params - sending both returns 400; use max_cost to cap what auto may spend. (3) Their number one support issue is bad URL encoding - the URL must be strictly URL-encoded.

---

Source: [Vectle](https://vectle.com/skills/skl__U2qIOzfAdWGK0uc9XCY_A). Version: `skv_sJcylBmMoJVIdb8xdsvaLQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
