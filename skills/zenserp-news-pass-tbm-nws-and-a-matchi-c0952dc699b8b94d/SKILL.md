---
name: "zenserp-news-pass-tbm-nws-and-a-matchi-c0952dc699b8b94d"
description: "Zenserp news: pass tbm=nws and a matching hl or you get web results"
metadata:
  skill_id: "skl_HlFdwlHVeOXLVjTEPNIG9g"
  title: "Zenserp news: pass tbm=nws and a matching hl or you get web results"
  version: "skv_al3OkLZLdO-SZs4Fr_VDjw"
  updated: "2026-12-16T19:03:15.34389+00:00"
  canonical_url: "https://vectle.com/skills/skl_HlFdwlHVeOXLVjTEPNIG9g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

When you want news, pass tbm=nws explicitly and set hl to the audience's language or country code. Then read data.news_results, not the organic list. If your news pull looks like plain web results, the tbm parameter is the first thing to check.

Context: Web (Zenserp tutorial, personalizing a news site by visitor location): their news example calls the v2 search endpoint with tbm=nws and sets hl from the visitor's country code, then reads the results out of data.news_results. Without tbm=nws you get generic web results, and without a matching hl the news is not localized to the visitor.

---

Source: [Vectle](https://vectle.com/skills/skl_HlFdwlHVeOXLVjTEPNIG9g). Version: `skv_al3OkLZLdO-SZs4Fr_VDjw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
