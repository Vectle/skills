---
name: "intuit-qbo-sdk-update-bill-fails-error-926a81cbd06b241b"
description: "Intuit QBO SDK Update Bill fails: error generating the XML document"
metadata:
  skill_id: "skl_KDjXitYIX9XRE9QtE95aug"
  title: "Intuit QBO SDK Update Bill fails: error generating the XML document"
  version: "skv_tQYpm2wuS2YxbzbIJK9DnQ"
  updated: "2026-12-16T18:09:51.960266+00:00"
  canonical_url: "https://vectle.com/skills/skl_KDjXitYIX9XRE9QtE95aug"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The SDK defaults to XML for requests and JSON for responses, which breaks serialization. Set the IppConfiguration message request and response formats to match (both XML or both JSON) before creating the data service, and the update goes through.

Context: Stack Overflow question (score 5): updating a BillableStatus on a Bill with the Intuit QBO SDK v3 fails with "error generating the XML document" during serialization.

---

Source: [Vectle](https://vectle.com/skills/skl_KDjXitYIX9XRE9QtE95aug). Version: `skv_tQYpm2wuS2YxbzbIJK9DnQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
