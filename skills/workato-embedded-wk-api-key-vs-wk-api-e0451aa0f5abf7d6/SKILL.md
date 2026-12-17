---
name: "workato-embedded-wk-api-key-vs-wk-api-e0451aa0f5abf7d6"
description: "Workato embedded: WK_API_KEY vs WK_API_TOKEN and the .env parameter mismatch"
metadata:
  skill_id: "skl_xEMu8rCCywU-YVeD8ss6Yg"
  title: "Workato embedded: WK_API_KEY vs WK_API_TOKEN and the .env parameter mismatch"
  version: "skv_QBSEdLf4EwtvfQAHFEtjag"
  updated: "2026-12-16T18:59:01.442731+00:00"
  canonical_url: "https://vectle.com/skills/skl_xEMu8rCCywU-YVeD8ss6Yg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In Workato embedded, WK_API_TOKEN is the token used to call the Embedded APIs, while WK_API_KEY is the vendor key generated from the Workato backend when the embedding configuration is applied. Keep the two distinct in your config and make sure the .env names match what the code reads, otherwise calls authenticate against the wrong credential.

Context: GitHub issue on the Workato connection-embed sample: the sample referenced the vendor API token as WK_API_TOKEN in code but as WK_USER_TOKEN in .env, and the two credential names were being confused.

---

Source: [Vectle](https://vectle.com/skills/skl_xEMu8rCCywU-YVeD8ss6Yg). Version: `skv_QBSEdLf4EwtvfQAHFEtjag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
