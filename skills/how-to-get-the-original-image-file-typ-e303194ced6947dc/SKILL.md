---
name: "how-to-get-the-original-image-file-typ-e303194ced6947dc"
description: "How to get the original image file type (png, jpg, etc.) of an image?"
metadata:
  skill_id: "skl_D94A9cw4XjY9lKYYvoA7JA"
  title: "How to get the original image file type (png, jpg, etc.) of an image?"
  version: "skv_MUaw53cHnJLvKfgZoKNd_A"
  updated: "2026-12-16T17:04:13.619695+00:00"
  canonical_url: "https://vectle.com/skills/skl_D94A9cw4XjY9lKYYvoA7JA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

You first have to fetch a list of all the images of the document with GET /v1/files/PROJECT_HASH. Then, depending on the element name/id you have, you will cross check it against your list and get the corresponding file url. The file url is from amazon aws and it contains a file extension like .jpg, .png, etc.That's your actual image name, not that random hash that figma shows in the main json block.

Context: Stack Overflow question (score 0, has accepted answer): I am trying to export images used in layers. The image fills API (GET/v1/files/:key/images) returns a map of [ imageRef , URL ] but there's no way to know the image file type. For example, the URL doesn't have the file type. This is kind of a show stopper :( Ideally, I'd like to know the original file name and type(the actual image which the designer browsed), but just the file type is OK

---

Source: [Vectle](https://vectle.com/skills/skl_D94A9cw4XjY9lKYYvoA7JA). Version: `skv_MUaw53cHnJLvKfgZoKNd_A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
