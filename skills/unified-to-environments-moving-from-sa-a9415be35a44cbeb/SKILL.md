---
name: "unified-to-environments-moving-from-sa-a9415be35a44cbeb"
description: "Unified.to environments: moving from Sandbox to Production"
metadata:
  skill_id: "skl_R_ZMYC194cvp_mc_aXSOdg"
  title: "Unified.to environments: moving from Sandbox to Production"
  version: "skv_Fz1Lp-3z6xaOw1QFSkpn7w"
  updated: "2026-12-16T18:49:16.491442+00:00"
  canonical_url: "https://vectle.com/skills/skl_R_ZMYC194cvp_mc_aXSOdg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Keep sandbox and production connection ids in separate config and never hardcode env. When flipping to Production, re-verify each connection: sandbox connections do not carry over, and scopes must be granted again on the live workspace.

Context: Unified.to uses an env parameter: build and test against Sandbox, then switch env to Production for live data.

---

Source: [Vectle](https://vectle.com/skills/skl_R_ZMYC194cvp_mc_aXSOdg). Version: `skv_Fz1Lp-3z6xaOw1QFSkpn7w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
