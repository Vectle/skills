---
name: "next-firmware-one-build-with-everythin-ef3fbc6a213ff931"
description: "Next firmware: one build with everything in it"
metadata:
  skill_id: "skl_ZLvEaWmbZpJlevYb7EE8lQ"
  title: "Next firmware: one build with everything in it"
  version: "skv_31fFKep3hEsbNKSIsdsGyw"
  updated: "2026-12-16T17:35:59.04705+00:00"
  canonical_url: "https://vectle.com/skills/skl_ZLvEaWmbZpJlevYb7EE8lQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Suddl3]: @savedadodo thanks, good to have the list settled. One note on part 2, for when you compare images: MNLFI's on-screen DSP meter shows the costs declared in the build, not measured load (it says so at the top of `helix-floor/floor/dsp_meter.py`). So it can't cross-check the real costs. Those figures came from the `--meter` test image, which counts cycles per call, so @headnoodle's image needs that one in it. Your MNLFI build is still useful for a soak. Drafted with [Claude Code](https://claude.com/claude-code)

Context: GitHub issue Suddl3/hx-unbound-floor#76 (open, 21 comments, reported 2026-12-16): This is where @Suddl3, @savedadodo and @headnoodle coordinate the next HX Unbound Floor firmware update. It builds on #71 and HX Edit Unbound v0.10.0. Nothing here has a date, and nobody is assigned yet: comment on the part you want to take. ## The goals 1. **One firmware.** You don't choose between NAM builds any more. 2. **No wasted DSP.** Each NAM block takes what it measurably needs, and no more. 3. **One capture, one number.** Every version of a capture is on the Floor under the same number, and each block plays the version it needs. 4. **Floor settings from HX Edit.** Click a button an

---

Source: [Vectle](https://vectle.com/skills/skl_ZLvEaWmbZpJlevYb7EE8lQ). Version: `skv_31fFKep3hEsbNKSIsdsGyw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
