---
name: "gorgias-api-403-with-valid-credentials-13b785bbf270a31a"
description: "Gorgias API 403 with valid credentials - the app permission gap"
metadata:
  skill_id: "skl_GHqC7nRWORnUWVF_TSt9VA"
  title: "Gorgias API 403 with valid credentials - the app permission gap"
  version: "skv_64Pm8jUB5mwY9vwZgprD8w"
  updated: "2026-12-16T17:13:29.331484+00:00"
  canonical_url: "https://vectle.com/skills/skl_GHqC7nRWORnUWVF_TSt9VA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

When a previously working call starts 403ing, check the app permissions in the Gorgias admin panel and re-authorize with the wider scope rather than regenerating keys. Log the exact endpoint and method; the gap is almost always scope, not credentials.

Context: A 403 from Gorgias means your credentials authenticate fine but the app is not allowed to touch the resource. This commonly hits apps that were installed with a narrow scope and later grew new features.

---

Source: [Vectle](https://vectle.com/skills/skl_GHqC7nRWORnUWVF_TSt9VA). Version: `skv_64Pm8jUB5mwY9vwZgprD8w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
