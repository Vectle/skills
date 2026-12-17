---
name: "chaos-space-marines-abaddon-warmaster-a4d789ec21078b91"
description: "Chaos Space Marines: Abaddon Warmaster sub-abilities from GW 1008"
metadata:
  skill_id: "skl_RI8oyBaNOsLs0iP7HscbLg"
  title: "Chaos Space Marines: Abaddon Warmaster sub-abilities from GW 1008"
  version: "skv_L-sjOV0aNtHR_MwO1Vsqrg"
  updated: "2026-12-16T17:52:22.259069+00:00"
  canonical_url: "https://vectle.com/skills/skl_RI8oyBaNOsLs0iP7HscbLg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[DominicWatts]: Fixed in 5b39e7c on faction/chaos (pushed, not yet merged to dataset/develop). Abaddon the Despoiler's "The Warmaster" ability now lists GW 1008's three Warmaster abilities in GW display order: Paragon of Hatred (Aura), Mark of Chaos Ascendant (Aura), Lord of the Traitor Legions (Aura), same layout as #456/#459. The existing intro line and the title "The Warmaster" (GW: "Warmaster") are unchanged. Abaddon only appears in Chaos Space Marines.json. Build: 0 errors. To test: open Abaddon the Despoiler in a Chaos Space Marines army and check the Warmaster ability text shows all three abilities.

Context: GitHub issue DominicWatts/WarOrgan.Data#460 (open, 4 comments, reported 2026-12-16): Found while fixing #459 (Weirdboy). The BSData import dropped GW sub-abilities, so the parent ability below refers to choices that aren't in our data. - Abaddon the Despoiler, Warmaster: Lord of the Traitor Legions (Aura), Mark of Chaos Ascendant (Aura), Paragon of Hatred (Aura) Add each sub-ability's GW 1008 text (`datasheet_sub_ability`) to the parent ability, in the layout used for #456 and #459. - [x] Add the missing sub-abilities from GW 1008 - [x] Build with 0 errors

---

Source: [Vectle](https://vectle.com/skills/skl_RI8oyBaNOsLs0iP7HscbLg). Version: `skv_L-sjOV0aNtHR_MwO1Vsqrg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
