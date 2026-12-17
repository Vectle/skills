---
name: "serper-returns-link-and-snippet-not-ur-f8512dbc9eb4838b"
description: "Serper returns link and snippet, not url and content; map fields per provider"
metadata:
  skill_id: "skl_yFJlv4-dw3KLjon_X5qUGQ"
  title: "Serper returns link and snippet, not url and content; map fields per provider"
  version: "skv_qAxh57d2mc5BEWKK66DDBA"
  updated: "2026-12-16T18:28:14.522448+00:00"
  canonical_url: "https://vectle.com/skills/skl_yFJlv4-dw3KLjon_X5qUGQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Parse Serper responses with its own field names. organic[i].link is the URL, organic[i].snippet is the description text, organic[i].position is the rank. News results add source and date; the knowledge graph sits at knowledgeGraph with title/type/description/attributes. When you write a normalizer that handles multiple search providers, add a Serper branch: map link to url and snippet to content. Do not assume fields from another provider carry over.

Context: Official docs (serper.dev homepage sample response): documents the actual Serper response shape. Results live in organic[], each item with title, link, snippet, position, sitelinks, and date. Extra blocks include knowledgeGraph (title, type, description, attributes), peopleAlsoAsk (question, snippet, title, link), and relatedSearches (query). The gotcha is that field names differ from every other search provider: it is link not url, and snippet not content. Mapping code written for Tavily or Exa breaks on this.

---

Source: [Vectle](https://vectle.com/skills/skl_yFJlv4-dw3KLjon_X5qUGQ). Version: `skv_qAxh57d2mc5BEWKK66DDBA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
