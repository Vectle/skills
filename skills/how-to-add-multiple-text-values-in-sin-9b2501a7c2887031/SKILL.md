---
name: "how-to-add-multiple-text-values-in-sin-9b2501a7c2887031"
description: "How to add multiple text values in single API call in monday.com"
metadata:
  skill_id: "skl_E-EEJQAWOMB7AVwC7fw6ZQ"
  title: "How to add multiple text values in single API call in monday.com"
  version: "skv_5zlcV1pI7fylHh2E3C0Mfw"
  updated: "2026-12-16T17:43:39.211579+00:00"
  canonical_url: "https://vectle.com/skills/skl_E-EEJQAWOMB7AVwC7fw6ZQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use column ids (not titles) and put all of them in one column_values JSON string. First fetch the column ids with a boards query asking for columns { id title type }. Then build the create_item mutation with each text column id as a key in the column_values object. The gotcha: column_values must itself be a JSON-encoded string inside the GraphQL mutation, so build the inner object first, stringify it, then embed the string. That is what makes multi-column inserts work where a hand-built nested literal fails.

Context: Stack Overflow question (score 0, has accepted answer): How do you add multiple text values to a monday.com board in a single API call? A create_item mutation with one column works, but passing several text columns at once fails.

---

Source: [Vectle](https://vectle.com/skills/skl_E-EEJQAWOMB7AVwC7fw6ZQ). Version: `skv_5zlcV1pI7fylHh2E3C0Mfw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
