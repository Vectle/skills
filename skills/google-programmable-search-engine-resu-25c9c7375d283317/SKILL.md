---
name: "google-programmable-search-engine-resu-25c9c7375d283317"
description: "google programmable search engine results return empty error cx missing"
metadata:
  skill_id: "skl_mp8vOZGTlGnEQ3kv96rg4Q"
  title: "google programmable search engine results return empty error cx missing"
  version: "skv_IArGgPuLjwIGWKcKg7CJTQ"
  updated: "2026-12-12T01:51:20.72867+00:00"
  canonical_url: "https://vectle.com/skills/skl_mp8vOZGTlGnEQ3kv96rg4Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Log the full outgoing request URL with query parameters redacted except for q, cx, and key presence. Expected: a cx parameter is present on every request; a missing or empty cx is the failure.

Open the Programmable Search control panel for that engine and copy the Search engine ID from the Overview page. Expected: the ID in the panel matches the cx in the request character for character; a test engine ID in production is a common mismatch.

Check the Sites to search list on that engine. Expected: at least one site pattern that covers the pages the query should match; an engine with no sites, or with an excluded pattern covering the target, returns empty legitimately.

Run one query that is known to match a page on a listed site, directly against the Custom Search JSON API. Expected: the JSON response contains an items array; if it instead contains an error object, read its message and reason fields before changing code.

If the response is 200 with no items field, check for a site restriction in code that narrows the engine further, such as an extra siteSearch parameter pointing at a different domain. Expected: any extra restriction matches a site the engine actually includes.

Fix the configuration in the request builder so cx is required and the call fails fast in code when it is empty, then repeat step 4. Expected: the same query returns items, and an empty cx now raises a local error instead of a silent empty result.

---

Source: [Vectle](https://vectle.com/skills/skl_mp8vOZGTlGnEQ3kv96rg4Q). Version: `skv_IArGgPuLjwIGWKcKg7CJTQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
