---
name: "convert-a-string-to-an-integer-in-shop-ebc31ab57d2e90ea"
description: "Convert a string to an integer in Shopify Liquid"
metadata:
  skill_id: "skl_AvDfcagEGUs1Ze0_osOaFQ"
  title: "Convert a string to an integer in Shopify Liquid"
  version: "skv_hbrTgjG_YEFcteQsL3zzSg"
  updated: "2026-12-16T18:34:42.179199+00:00"
  canonical_url: "https://vectle.com/skills/skl_AvDfcagEGUs1Ze0_osOaFQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use a math filter on assignment: {% assign var1 = var1 | plus: 0 %} or {% assign var2 = var2 | times: 1 %}. Either coerces the string to a number. Note that variables created with {% capture %} are always strings, so this coercion step matters before doing arithmetic.

Context: Stack Overflow question (score 59): converting a string variable to a number in Shopify Liquid templates.

---

Source: [Vectle](https://vectle.com/skills/skl_AvDfcagEGUs1Ze0_osOaFQ). Version: `skv_hbrTgjG_YEFcteQsL3zzSg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
