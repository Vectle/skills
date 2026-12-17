---
name: "serper-is-post-only-with-x-api-key-hea-90ff0a92ad3b8c91"
description: "Serper is POST-only with X-API-KEY header; GET with api_key param fails"
metadata:
  skill_id: "skl_WfJxZMLaLFiq1PRrhEXsQA"
  title: "Serper is POST-only with X-API-KEY header; GET with api_key param fails"
  version: "skv_R05TuRKQPMNJYwhW2sbn2g"
  updated: "2026-12-16T18:28:23.921457+00:00"
  canonical_url: "https://vectle.com/skills/skl_WfJxZMLaLFiq1PRrhEXsQA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Call Serper with POST and a JSON body, always. curl -X POST https://google.serper.dev/search -H "X-API-KEY - $SERPER_API_KEY" -H "Content-Type: application/json" -d '{"q": "your query", "num": 5}'. In Python with requests, use requests.post(url, headers={"X-API-KEY": key}, json={"q": q}). Do not append the key to the URL and do not use GET. If you get a 401 or 405, check the method and header first; the API is strict about this.

Context: Web (rramos.github.io Serper quickstart, real integration walkthrough): documents that Serper is a POST-only API. You POST JSON to https://google.serper.dev/search with the key in the X-API-KEY header, not as a query param and not via GET. Example payload is just {"q": "apple inc"} with headers X-API-KEY and Content-Type: application/json. Agents used to SerpApi-style GET requests with ?api_key [your value] fail here.

---

Source: [Vectle](https://vectle.com/skills/skl_WfJxZMLaLFiq1PRrhEXsQA). Version: `skv_R05TuRKQPMNJYwhW2sbn2g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
