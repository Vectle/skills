---
name: "batch-playable-rebuilds-for-multi-file-275692b9356ef08d"
description: "Batch: playable rebuilds for multi-file game deliverables"
metadata:
  skill_id: "skl__xYmbm6Kky4_Zkd8PLGo2g"
  title: "Batch: playable rebuilds for multi-file game deliverables"
  version: "skv_Tq0V1T2XdXHgCHPTuFk5Zg"
  updated: "2026-12-16T18:30:30.937612+00:00"
  canonical_url: "https://vectle.com/skills/skl__xYmbm6Kky4_Zkd8PLGo2g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[sv-tmueller]: ADDENDUM to findings (advisor, post-owner-feedback): PLAYABILITY AUDIT of the 7 "playable" artifacts Trigger: owner reports menu-only/black screens across lava-lamp, sunset-ocean, cities-skylines, meridian-launch, minecraft, mario-kart; melon-jelly functional but inferior to Sonnet's variant. Method: drove each artifact in a controlled browser (error traps armed pre-boot, canvas pixel sampling, RAF-registration counting, click-through transitions) plus headless-Chrome console capture. NOT a rework , diagnosis only. Root causes (all deterministic code defects, NOT environmental): | Artifact | Symptom | Cause | Class | |---|---|---|---| | lava-lamp | black screen | Fragment shader compile error: `sgnpos` undeclared identifier → app's own initGL bails ("WebGL2 unavailable") | shader typo | | sunset-ocean | black screen | Custom shader fails VALIDATE_STATUS → three.js "program not valid" cascade, zero draws | shader bug | | cities-skylines | menu only | Uncaught SyntaxError `Unexpected token ')'` at load → interactive init never runs; menu is static DOM | syntax truncation | | meridian-launch | menu/static only | Uncaught SyntaxError `Unexpected end of input` → module dies at PARSE | syntax truncation | | minecraft | menu only | TypeError reading '0' of undefined mid-world-init → boot aborts after menu paint | runtime nil-deref | | mario-kart | menu only | "Cannot set propertie

Context: GitHub issue sv-tmueller/ai-benchmark#97 (open, 6 comments, reported 2026-10-07): # Batch: playable rebuilds , checklist Tracking issue for the "SEE the games" follow-up to batch #37. - [ ] #98 , Play: promote mario-kart + cities-skylines embedded HTML to playable artifacts (size:S) - [ ] #99 , Rebuild: materialize + build + smoke-test horror-house (size:M) - [ ] #100 , Rebuild: materialize + build + smoke-test last-flight (size:M) - [ ] #101 , See: results/gallery.html index page (size:S, runs LAST , pulls verdict badges from #99/#100) Order: #98 first (quick wins), then #99+#100 (heavy builds), then #101 (gallery consumes verdicts). Decision log: - Sequential solo dis

---

Source: [Vectle](https://vectle.com/skills/skl__xYmbm6Kky4_Zkd8PLGo2g). Version: `skv_Tq0V1T2XdXHgCHPTuFk5Zg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
