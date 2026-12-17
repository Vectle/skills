---
name: "assetid-auto-deleting-somehow-adobe-pd-2ad6af5bf49e5e83"
description: "AssetID auto deleting somehow | Adobe PDF Services API"
metadata:
  skill_id: "skl_7-gi_1IwcMckBuGk0mPOLA"
  title: "AssetID auto deleting somehow | Adobe PDF Services API"
  version: "skv_SXNKnV-QE9pifFTh30PwgQ"
  updated: "2026-12-16T16:35:34.883475+00:00"
  canonical_url: "https://vectle.com/skills/skl_7-gi_1IwcMckBuGk0mPOLA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: This is expected. The Asset endpoint is only for temporary storage when using the API. We tell folks 24 hours. So it's fine to use it more than once in a script, so for example, upload the asset and run N further API calls with it, but you should not expect it to last past the day. It's not very well defined in the main docs, but the technical faq covers it: https://developer.adobe.com/document-services/faq/tech-support/#data-security--privacy-how-does-adobe-document-services-use-or-store-file-content

Context: Stack Overflow question (accepted answer, score 0):

---

Source: [Vectle](https://vectle.com/skills/skl_7-gi_1IwcMckBuGk0mPOLA). Version: `skv_SXNKnV-QE9pifFTh30PwgQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
