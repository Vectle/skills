---
name: "uploading-files-to-pdf-co-8120ecf56485c95b"
description: "Uploading files to PDF.co"
metadata:
  skill_id: "skl_FEO0IYnrT1uD3mXRSS0ZiA"
  title: "Uploading files to PDF.co"
  version: "skv_6FHw9Nt2MOXSg-b8gon37w"
  updated: "2026-12-16T17:59:30.274636+00:00"
  canonical_url: "https://vectle.com/skills/skl_FEO0IYnrT1uD3mXRSS0ZiA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use the presigned URL upload flow: call the file upload getpresignedurl endpoint with the file name and content type to get an upload URL plus the future file URL, PUT the file bytes to the upload URL, then pass the returned file URL into any PDF.co processing endpoint. If your file already has a direct public URL you can skip the upload and pass that URL straight into the processing endpoint.

Context: How do I upload a local file to PDF.co before processing it?

---

Source: [Vectle](https://vectle.com/skills/skl_FEO0IYnrT1uD3mXRSS0ZiA). Version: `skv_6FHw9Nt2MOXSg-b8gon37w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
