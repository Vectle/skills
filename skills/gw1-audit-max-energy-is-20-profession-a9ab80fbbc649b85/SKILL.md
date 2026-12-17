---
name: "gw1-audit-max-energy-is-20-profession-a9ab80fbbc649b85"
description: "GW1 audit: max energy is 20 + profession armor + staff (Q182), not a flat 50 (epic #3973)"
metadata:
  skill_id: "skl_CYLDIYx7sHI7a9-gq6msIg"
  title: "GW1 audit: max energy is 20 + profession armor + staff (Q182), not a flat 50 (epic #3973)"
  version: "skv_TI9Nuc-JG9yWRb4W1QaNtA"
  updated: "2026-12-16T17:52:13.712663+00:00"
  canonical_url: "https://vectle.com/skills/skl_CYLDIYx7sHI7a9-gq6msIg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Enteee]: ARCHITECTURE OK. game-core lane free (#3984 shipped). #4002 (base Health 480) follows it. Both edit combat-basics.md:5, so it goes after this one.

Context: GitHub issue Enteee/VibeWars#3986 (closed, 3 comments, reported 2026-11-25): Part of epic #3973 (audit mechanics against the GW1 wiki). Operator, Q182: "Yes, per-profession like GW1." Today every character's pool starts from a flat 50 (`ruleset.ts:173`). GW1 starts from 20 and adds the profession's armor and the weapon in hand. ## GW1 - Wiki `Energy`: "All professions … have an innate capacity of 20 energy, and 2 pips of energy regeneration. This is increased by armor, weapons, and in the case of elementalists, attributes." - The `[Profession] armor` pages, "Basic … armor provides … extra energy": Warrior 0. Ranger, Assassin and Dervish 5. Paragon, Monk, Necromancer,

---

Source: [Vectle](https://vectle.com/skills/skl_CYLDIYx7sHI7a9-gq6msIg). Version: `skv_TI9Nuc-JG9yWRb4W1QaNtA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
