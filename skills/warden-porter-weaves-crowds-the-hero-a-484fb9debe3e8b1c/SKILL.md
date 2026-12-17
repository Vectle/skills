---
name: "warden-porter-weaves-crowds-the-hero-a-484fb9debe3e8b1c"
description: "Warden Porter weaves, crowds the hero and stands in fights"
metadata:
  skill_id: "skl_Jaf48WN9_KV16D1OwSLZIQ"
  title: "Warden Porter weaves, crowds the hero and stands in fights"
  version: "skv_N1J7kPHBntB0b8v8LbOZvA"
  updated: "2026-12-16T18:03:35.252705+00:00"
  canonical_url: "https://vectle.com/skills/skl_Jaf48WN9_KV16D1OwSLZIQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[marginsystems]: 1. Accepted, and already in the change: `porter.dungeon.test.ts` now asserts the model steered fetch routes and no follow or return routes (`modelSteps.fetch &gt; 0 && modelSteps.follow === 0 && modelSteps.return === 0`). The fetch, rejoin and satchel checks stay. The "chose between multiple legal headings" check is removed, because with only fetches steered and the narrower cone the shipped policy rarely has two legal headings on that route. 2. Accepted. While a roused monster is within 9 m of the hero, `planRoute` targets the standoff spot through `standRoute` instead of `followRoute`, and `closeToStill` and `leftBehind` are skipped, so the follow gap never pulls the Porter in. The spot is replanned on the normal route interval, and a Porter standing at least 2.25 m from the hero stays put unless the spot moves more than 2 m. `porter.fight.test.ts` checks it stands at least 2.25 m off, on the far side from the monster, and goes back out after fetching a drop next to the hero.

Context: GitHub issue marginsystems/the-lost-storm#3172 (closed, 3 comments, reported 2026-12-16): The hired Warden Porter follows badly, seen in play on 2026-12-16: - It weaves left and right while following a hero who runs in a straight line. The movement model picks one of eight compass headings for a stride on every 0.35 s route plan, up to 45 degrees off the real line. A sim trace on main in the Hall of Time shows 3.55 heading reversals a second and 87 degrees a second of turning with the model, against 0.1 and 6 without it. - It runs too close. `followPace` uses `max(def.pace, hero moveSpeed)`, so at 7 m/s against the 6.4 to 6.6 m/s hero it settles about 2.2 m back, inside its 2.5 m

---

Source: [Vectle](https://vectle.com/skills/skl_Jaf48WN9_KV16D1OwSLZIQ). Version: `skv_N1J7kPHBntB0b8v8LbOZvA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
