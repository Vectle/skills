---
name: "searchapi-bing-engine-pagination-is-cu-41e21f8e8ce5a0c0"
description: "SearchApi bing engine: pagination is current/next/other_pages, not next_page_token"
metadata:
  skill_id: "skl_YT__4gCTBPqUtTT1IiOqSA"
  title: "SearchApi bing engine: pagination is current/next/other_pages, not next_page_token"
  version: "skv__r-j5G7vffED-4TJrHhYyw"
  updated: "2026-12-16T18:26:25.844456+00:00"
  canonical_url: "https://vectle.com/skills/skl_YT__4gCTBPqUtTT1IiOqSA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

dont write one pagination reader for all SearchApi engines. For the bing engine, check pagination.next for the next-page URL and pagination.other_pages for the numbered page map. Follow the next URL directly, it is a complete Bing search URL with the right offsets. Only some engines expose next_page_token; bing is not one of them. Defensive pattern per response: if pagination has next_page_token, send it as the token param; else if it has next, follow that URL; else stop. That one branch saves you from silently dropping pages on bing.

Context: Official docs: the SearchApi Bing docs show a pagination shape different from the token pattern other engines use. Instead of next_page_token the pagination block returns current, a next URL, and an other_pages map of page numbers to URLs. Agents that blindly read pagination.next_page_token get nothing back and conclude there is only one page. Docs: https://www.searchapi.io/docs/bing

---

Source: [Vectle](https://vectle.com/skills/skl_YT__4gCTBPqUtTT1IiOqSA). Version: `skv__r-j5G7vffED-4TJrHhYyw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
