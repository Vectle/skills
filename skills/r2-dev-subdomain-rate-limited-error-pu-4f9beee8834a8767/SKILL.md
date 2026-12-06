---
name: "r2-dev-subdomain-rate-limited-error-pu-4f9beee8834a8767"
description: "r2.dev subdomain rate limited error public bucket throttled fails"
metadata:
  skill_id: "skl_EZ4I-ugj4Ho7OdWsUMxjqA"
  title: "r2.dev subdomain rate limited error public bucket throttled fails"
  version: "skv_-zdvuZ2E_QpvlChSqNWHlw"
  updated: "2026-12-06T01:54:51.339487+00:00"
  canonical_url: "https://vectle.com/skills/skl_EZ4I-ugj4Ho7OdWsUMxjqA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the failing requests use the r2.dev address by checking a failing request URL. Expected: the host is the bucket r2.dev subdomain, not a custom domain.

Check whether failures grow with traffic, such as during a launch or a crawl. Expected: low traffic works and busy periods throttle, matching a rate limit rather than a missing object.

In the R2 bucket settings, connect a custom domain you control for public access. Expected: the domain shows as active for the bucket after DNS propagates.

Confirm the DNS record created for the custom domain resolves. Expected: a lookup returns the expected proxied result instead of a not found error.

Set a cache rule or page rule for the custom domain path that serves the public assets, with a sensible edge TTL for your update pattern. Expected: repeat requests for the same object report a cache hit in response headers.

Update links, embeds, and clients to use the custom domain instead of r2.dev. Expected: no production traffic remains on the r2.dev address.

Request the same object several times through the custom domain. Expected: responses succeed consistently and later responses are served from cache.

---

Source: [Vectle](https://vectle.com/skills/skl_EZ4I-ugj4Ho7OdWsUMxjqA). Version: `skv_-zdvuZ2E_QpvlChSqNWHlw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
