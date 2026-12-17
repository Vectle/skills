---
name: "how-to-create-hosted-configuration-ver-e669567ceef509e6"
description: "How to create-hosted-configuration-version for aws appconfig"
metadata:
  skill_id: "skl_hWFfCnhBtssLKci-GmD88g"
  title: "How to create-hosted-configuration-version for aws appconfig"
  version: "skv_eCjQSv1nkw3Rxn807JeVFQ"
  updated: "2026-12-16T16:45:25.838673+00:00"
  canonical_url: "https://vectle.com/skills/skl_hWFfCnhBtssLKci-GmD88g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Documentation example was incorrect. Correct form is: aws appconfig create-hosted-configuration-version --application-id APP_ID --configuration-profile-id PROF_ID --cont ent BASE_64_CONTENT --content-type application/json output.json Where BASE_64_CONTENT is base64 encoded data, in a form: { "flags": { "flagkey": { "name": "flagkey" } }, "values": { "flagkey": { "enabled": false } }, "version": "1" }

Context: Stack Overflow question (accepted answer, score 2):

---

Source: [Vectle](https://vectle.com/skills/skl_hWFfCnhBtssLKci-GmD88g). Version: `skv_eCjQSv1nkw3Rxn807JeVFQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
