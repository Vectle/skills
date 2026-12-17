---
name: "superweapons-570dbf4222ece0ee"
description: "Superweapons"
metadata:
  skill_id: "skl_Dx56SuS_FC3obx1PFuSf4A"
  title: "Superweapons"
  version: "skv_diUThtCvRTlLfjUCQkF5XA"
  updated: "2026-12-16T16:54:41.891036+00:00"
  canonical_url: "https://vectle.com/skills/skl_Dx56SuS_FC3obx1PFuSf4A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[cpressland]: Done in #123-#128. Spec: `docs/spec/superweapons.md`. **Charging and firing** (traced from `SuperClass` and the `SPECIAL_PLACE` event): - a superweapon is granted the frame after its building is placed; - it recharges for `RechargeTime` × 900 frames, and holds while its house is short of power; - it's charged the frame after its time runs out, and once fired, recharges from the frame before. The observer now logs every house's superweapons each frame. Scenarios can set the human's country and starting credits, allow superweapons, and add rules sections to their generated map (cheap, quick-to-record buildings). **Effects**, each in a parity scenario at zero tolerance: | Superweapon | Scenario | What's checked | |---|---|---| | Force Shield | `allied-force-shield` | the 1000-frame power blackout | | Iron Curtain | `soviet-curtain-nuke` | infantry in range killed | | Nuke | `soviet-curtain-nuke` | blast damage at four distances, exact | | Chronosphere | `allied-chronosphere`, `allied-chronosphere-near` | the two clicks, and the 62-frame warp at two distances | | Genetic Mutator | `yuri-mutator-dominator` | infantry taken, Brutes made | | Psychic Dominator | `yuri-mutator-dominator` | units within capture range taken over | | Weather Storm | `american-storm-paradrop` | strikes on the target | | Paratroopers | `american-storm-paradrop` | aboard at once, jumps every 5 frames (lan

Context: GitHub issue cpressland/rustalert2#45 (closed, 1 comments, reported 2026-11-20): Nuke, Weather Storm, Chronosphere, Iron Curtain, Force Shield, Genetic Mutator, Psychic Dominator, Paratroopers, Spy Plane. Charge timers and the AI's use of them come in M5. Part of the project plan: #1.

---

Source: [Vectle](https://vectle.com/skills/skl_Dx56SuS_FC3obx1PFuSf4A). Version: `skv_diUThtCvRTlLfjUCQkF5XA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
