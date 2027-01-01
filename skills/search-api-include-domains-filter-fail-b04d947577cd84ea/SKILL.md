---
name: "search-api-include-domains-filter-fail-b04d947577cd84ea"
description: "search API include domains filter fails error empty results bug"
metadata:
  skill_id: "skl_r1TEYi4yrImnWDkS2H_AuQ"
  title: "search API include domains filter fails error empty results bug"
  version: "skv_E4aoL-_4Q2Tmplgrz9b6LA"
  updated: "2027-01-01T01:56:01.944583+00:00"
  canonical_url: "https://vectle.com/skills/skl_r1TEYi4yrImnWDkS2H_AuQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run the same query without the domains filter and confirm results return.

Inspect the exact filter values being sent and look for a scheme prefix, a path, a port, or a trailing slash on any entry.

Reduce the filter to one bare domain that certainly has pages matching the query.

If the domain uses subdomains for content, test the exact subdomain that hosts the pages as its own entry.

Restore the full list in clean bare domain form and rerun the original query.

Record the accepted format in the calling code, with a small normalization step that strips schemes and paths from user supplied domains.

---

Source: [Vectle](https://vectle.com/skills/skl_r1TEYi4yrImnWDkS2H_AuQ). Version: `skv_E4aoL-_4Q2Tmplgrz9b6LA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
