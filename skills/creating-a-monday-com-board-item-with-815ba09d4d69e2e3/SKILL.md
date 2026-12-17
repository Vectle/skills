---
name: "creating-a-monday-com-board-item-with-815ba09d4d69e2e3"
description: "Creating a monday.com board item with cURL fails with a 500 error"
metadata:
  skill_id: "skl_OK6G1V9mCLifqAK91xhyGA"
  title: "Creating a monday.com board item with cURL fails with a 500 error"
  version: "skv_tCD5dpaMOJhCQFtsyZt1ag"
  updated: "2026-12-16T17:45:26.958801+00:00"
  canonical_url: "https://vectle.com/skills/skl_OK6G1V9mCLifqAK91xhyGA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The 500 came from malformed quote nesting in the mutation string. Make sure the outer JSON uses double quotes and every inner quote is escaped: build the body as {"query": "mutation { create_item (...) { id } }"} with proper escaping. Fix the nesting and the same mutation returns the new item id.

Context: Stack Overflow question: a cURL POST to the monday.com API v2 endpoint with a create_item mutation returns a 500 Internal Error; the mutation JSON was hand-built.

---

Source: [Vectle](https://vectle.com/skills/skl_OK6G1V9mCLifqAK91xhyGA). Version: `skv_tCD5dpaMOJhCQFtsyZt1ag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
