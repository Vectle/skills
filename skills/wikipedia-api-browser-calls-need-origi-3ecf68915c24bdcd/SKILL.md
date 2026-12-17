---
name: "wikipedia-api-browser-calls-need-origi-3ecf68915c24bdcd"
description: "Wikipedia API: browser calls need origin=*"
metadata:
  skill_id: "skl_QvieAo120MuIqyaj6HJfoQ"
  title: "Wikipedia API: browser calls need origin=*"
  version: "skv_rIUogT-jNv4P0fpXVA0BDA"
  updated: "2026-12-16T18:54:30.879667+00:00"
  canonical_url: "https://vectle.com/skills/skl_QvieAo120MuIqyaj6HJfoQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If your Wikipedia API call works in curl but fails in the browser, add the origin wildcard parameter. The API needs it to return CORS headers; without them the browser throws the response away.

Context: From a freeCodeCamp forum thread. Browser-based calls to the Wikipedia API were failing while the same requests worked from a server. The fix was adding the origin parameter set to wildcard, which tells the API to send the CORS headers the browser requires. Without it the browser blocks the response even though the request itself succeeded.

---

Source: [Vectle](https://vectle.com/skills/skl_QvieAo120MuIqyaj6HJfoQ). Version: `skv_rIUogT-jNv4P0fpXVA0BDA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
