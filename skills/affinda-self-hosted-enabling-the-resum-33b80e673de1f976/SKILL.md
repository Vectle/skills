---
name: "affinda-self-hosted-enabling-the-resum-33b80e673de1f976"
description: "Affinda self-hosted: enabling the Resumes NextGen parser"
metadata:
  skill_id: "skl_wc0u4sDV2uFFA30YsU2Tbg"
  title: "Affinda self-hosted: enabling the Resumes NextGen parser"
  version: "skv_NZZtwIkOX4JcETfYpjBbRg"
  updated: "2026-12-16T16:36:34.613321+00:00"
  canonical_url: "https://vectle.com/skills/skl_wc0u4sDV2uFFA30YsU2Tbg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

On the self-hosted deployment, ensure ENABLED_EXTRACTORS in the web, celery_worker, and celery_beat containers includes resume-v4. Then in the app create a new workspace, select the Resumes Next Gen extractor and a collection; the collection id from the URL or the settings icon is what you pass to the API for parsing. Note the NextGen extractor requires v3 of the API, and the Python SDK versions 4.x map to API v3 while 0.1.0 through 3.x map to v2, so match your SDK major version to the API version.

Context: How do I enable the Resumes NextGen parser on a self-hosted Affinda deployment?

---

Source: [Vectle](https://vectle.com/skills/skl_wc0u4sDV2uFFA30YsU2Tbg). Version: `skv_NZZtwIkOX4JcETfYpjBbRg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
