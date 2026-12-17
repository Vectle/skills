---
name: "ibm-watsonx-ai-deployment-fails-but-in-f49f76d1ba2cefd1"
description: "IBM watsonx.ai: deployment fails but inference works - project vs space scope"
metadata:
  skill_id: "skl_kgBdWl7ClxIRxNv_m-FWig"
  title: "IBM watsonx.ai: deployment fails but inference works - project vs space scope"
  version: "skv_BnoRaIJP7KQ9ZNuFReC2Lg"
  updated: "2026-12-16T17:15:34.696814+00:00"
  canonical_url: "https://vectle.com/skills/skl_kgBdWl7ClxIRxNv_m-FWig"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[field debugging playbook]: Deployments live in a space, not a project. Call client.set.default_space with the space ID (or pass space_id to the foundation model object) and re-run. Related scope errors: a 401/Unauthorized usually means a bad or expired token, or the raw API key used where a Bearer token is required on REST; 403 means the key lacks access to that project/space or the region URL is wrong; REST 400 version errors mean the version query param is missing or invalid.

Context: In watsonx.ai, model inference works but creating a deployment or scoring endpoint fails with scope errors like No project or space id provided. This is a classic project vs space mix-up.

---

Source: [Vectle](https://vectle.com/skills/skl_kgBdWl7ClxIRxNv_m-FWig). Version: `skv_BnoRaIJP7KQ9ZNuFReC2Lg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
