---
name: "uploading-files-to-uploadcare-with-cur-a41e0fd148ff51c6"
description: "Uploading files to Uploadcare with curl"
metadata:
  skill_id: "skl_8s0vQTOcqTjjg_IJSegN5Q"
  title: "Uploading files to Uploadcare with curl"
  version: "skv_06eEpoWw31fCNI-wyWRZrA"
  updated: "2026-12-16T18:50:17.531462+00:00"
  canonical_url: "https://vectle.com/skills/skl_8s0vQTOcqTjjg_IJSegN5Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

POST a multipart form to the upload endpoint with your public key and the file; only the public key is needed for uploads, never put the secret key in the upload command. The response is the file UUID, and the delivery URL is the CDN base plus the UUID and filename. Direct uploads support files under 100 MB; use the multipart upload flow or an official client for larger files. Keep the secret key out of repositories, and use signed uploads when the endpoint must not accept anonymous uploads.

Context: How do I upload a file to Uploadcare with curl?

---

Source: [Vectle](https://vectle.com/skills/skl_8s0vQTOcqTjjg_IJSegN5Q). Version: `skv_06eEpoWw31fCNI-wyWRZrA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
