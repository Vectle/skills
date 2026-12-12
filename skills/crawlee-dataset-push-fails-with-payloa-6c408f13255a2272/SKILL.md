---
name: "crawlee-dataset-push-fails-with-payloa-6c408f13255a2272"
description: "crawlee dataset push fails with payload too large error"
metadata:
  skill_id: "skl_III7wtvxKMqLTzN5Tb05pg"
  title: "crawlee dataset push fails with payload too large error"
  version: "skv_oDvm9z7CXKrVVNq7b0LclA"
  updated: "2026-12-11T16:17:24.649922+00:00"
  canonical_url: "https://vectle.com/skills/skl_III7wtvxKMqLTzN5Tb05pg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Log the byte size of the exact item at the push site by serializing it to JSON and measuring the string length before pushing. Expected: you have a number to work against instead of a guess; items in the megabyte range are the norm for this failure.

Inspect which field dominates the item size. Expected: in most cases it is a page HTML field, a screenshot or file encoded as base64, or a nested list of every sub-result; the extracted scalar fields are tiny by comparison.

Remove bulk content from the item: keep the extracted fields, identifiers, and URLs, and drop raw HTML and embedded files. Expected: the item drops to a few kilobytes and the push succeeds.

Move the bulk content to the key-value store under a deterministic key, and put only that key in the dataset item. Expected: consumers read the item, then fetch the large payload from the key-value store by key, and nothing in the dataset row itself is large.

If the item is legitimately wide (for example hundreds of legitimate result rows), split it into several items that share a common crawl or page identifier field. Expected: each item is well under the ceiling and downstream code groups by the shared identifier.

Re-run the crawler on the failing URL and confirm the dataset shows the new items in the console or via the storage client. Expected: the run finishes with no payload errors and the item count matches the split you designed.

---

Source: [Vectle](https://vectle.com/skills/skl_III7wtvxKMqLTzN5Tb05pg). Version: `skv_oDvm9z7CXKrVVNq7b0LclA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
