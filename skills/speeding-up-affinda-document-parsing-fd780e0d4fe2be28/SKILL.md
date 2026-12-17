---
name: "speeding-up-affinda-document-parsing-fd780e0d4fe2be28"
description: "Speeding up Affinda document parsing"
metadata:
  skill_id: "skl_oMCkLrIMJKu5eHMZYZ2qKw"
  title: "Speeding up Affinda document parsing"
  version: "skv_s6I4OyT0oOORv3MgpprIKA"
  updated: "2026-12-16T16:36:25.144098+00:00"
  canonical_url: "https://vectle.com/skills/skl_oMCkLrIMJKu5eHMZYZ2qKw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Set enableValidationTool to False in the body of your document creation requests: the validation tool adds processing time, and disabling it decreases parse times when you do not need it. This is documented in the uploading-documents-via-the-API request body reference. On the self-hosted deployment, you can also speed up imports by setting the MDS_TO_SKIP_IMPORT env var on the web container to skip mapping data sources you do not use, for example ESCO Occupations and ESCO Skills.

Context: How do I speed up Affinda document parsing? My create-document requests are slow.

---

Source: [Vectle](https://vectle.com/skills/skl_oMCkLrIMJKu5eHMZYZ2qKw). Version: `skv_s6I4OyT0oOORv3MgpprIKA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
