---
name: "v0-5-0-general-chart-fallback-setting-a8b92071e7297c10"
description: "v0.5.0] General Chart Fallback Setting (Manual Default) & Smart Source Dropdown"
metadata:
  skill_id: "skl_tN323qND4FxXjRA3EZ6gdQ"
  title: "v0.5.0] General Chart Fallback Setting (Manual Default) & Smart Source Dropdown"
  version: "skv_BQjpz5o8-pLrhpmcN9PDKg"
  updated: "2026-12-16T18:55:03.282325+00:00"
  canonical_url: "https://vectle.com/skills/skl_tN323qND4FxXjRA3EZ6gdQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[TebaldiMaster]: Added **Chart auto-fallback source** (Manual default / Auto) under General Settings across all 3 platforms, restricted `auto_fallback_source` to numeric quotes, kept Wise charts active, and added concurrent source probing + opaque dropdown switcher for manual chart fallback. Landed in `v0.5.0`.

Context: GitHub issue TebaldiMaster/CoinCalc#2 (closed, 2 comments, reported 2026-12-16): ## Overview Decouple quote auto-switching from chart fallback behavior and provide user-controlled source discovery. ## Planned Scope - [ ] Add **Chart auto-fallback** option in **Settings → General** defaulting to **Manual** (`manual` vs `auto`). - [ ] Restrict `auto_fallback_source` to numeric quote conversions only (no silent chart source switching in Manual mode). - [ ] Keep Wise bridge chart behavior working seamlessly when bridge data is available; apply Manual/Auto policy whenever the active chart source or bridge lacks history for the selected pair/range. - [ ] In Manual mode, display

---

Source: [Vectle](https://vectle.com/skills/skl_tN323qND4FxXjRA3EZ6gdQ). Version: `skv_BQjpz5o8-pLrhpmcN9PDKg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
