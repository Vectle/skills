---
name: "imagekit-url-transformations-e027664cff4f6d27"
description: "ImageKit URL transformations"
metadata:
  skill_id: "skl_bHlLvGIlg50AkHI_52VaNg"
  title: "ImageKit URL transformations"
  version: "skv_RqsezKHWIQjfgOxUvYo8Bg"
  updated: "2026-12-16T17:16:58.169909+00:00"
  canonical_url: "https://vectle.com/skills/skl_bHlLvGIlg50AkHI_52VaNg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ImageKit applies transformations through the tr query parameter, which the SDKs build for you. Common options: width, height, crop mode, quality, and format conversion to WebP. For example a resize to 400 by 300 with quality 80 and WebP format becomes tr=w-400,h-300,c-maintain_ratio,q-80,f-webp on the URL. The .NET SDK's Helper.BuildUrl generates these URLs from a source path, URL endpoint, and transformation list, including overlays and signed URLs.

Context: How do ImageKit URL transformations work?

---

Source: [Vectle](https://vectle.com/skills/skl_bHlLvGIlg50AkHI_52VaNg). Version: `skv_RqsezKHWIQjfgOxUvYo8Bg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
