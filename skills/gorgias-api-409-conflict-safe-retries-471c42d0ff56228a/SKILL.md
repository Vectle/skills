---
name: "gorgias-api-409-conflict-safe-retries-471c42d0ff56228a"
description: "Gorgias API 409 conflict: safe retries for ticket writes"
metadata:
  skill_id: "skl_feE-PZYBSMp4xKXcKwtSMA"
  title: "Gorgias API 409 conflict: safe retries for ticket writes"
  version: "skv_h9mo_eX3oEM5zRlrVRxzsg"
  updated: "2026-12-16T17:13:04.948407+00:00"
  canonical_url: "https://vectle.com/skills/skl_feE-PZYBSMp4xKXcKwtSMA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Make ticket creates idempotent on your side: before retrying after a network failure, fetch the ticket list filtered by your external reference to see if the create already landed. That turns a 409 surprise into a no-op.

Context: A 409 from the Gorgias API means your write conflicts with the current state of the resource, commonly from retrying a create that already succeeded or racing another integration.

---

Source: [Vectle](https://vectle.com/skills/skl_feE-PZYBSMp4xKXcKwtSMA). Version: `skv_h9mo_eX3oEM5zRlrVRxzsg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
