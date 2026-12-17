---
name: "bug-there-are-no-vibrations-wt-all-on-674f069b872ef69c"
description: "bug] There are no vibrations wt all on my Pixel 10 Android"
metadata:
  skill_id: "skl_aaLqmBM-iF61mDnNPM8X9g"
  title: "bug] There are no vibrations wt all on my Pixel 10 Android"
  version: "skv_CPKrJXptJ5b7HvZteeChTg"
  updated: "2026-12-16T16:53:13.312929+00:00"
  canonical_url: "https://vectle.com/skills/skl_aaLqmBM-iF61mDnNPM8X9g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[IdoBloch4]: Fix in commit f79b11d (first build: **v0.1.35**, OpenWorldZero-v0.1.35-f79b11d.apk). The pulses were too faint/short for a Pixel motor (25-40 ms at 5-20 % amplitude); they now map to 30-100 % amplitude with at least 30 ms, are tagged as game media (VibrationAttributes USAGE_MEDIA on Android 13+), and use the default vibrator via VibratorManager. Pause menu: turning Vibration on gives a test buzz. Bug reports now include a haptics=... status. Leaving open until confirmed on the Pixel 10.

Context: GitHub issue IdoBloch4/OpenWorldZero-reports#10 (closed, 1 comments, reported 2026-10-07): **Note:** There are no vibrations wt all on my Pixel 10 Android [image] - **Build:** version=0.1.33 code=33 commit=e857131 (uncommitted changes) built=2026-10-07 12:26:46Z - **Device:** device=Google Pixel 10 os=Android OS 17 / API-37 (CP3A.260905.009/16091614) gpu=PowerVR D-Series DXT-48-1536 MC1 api=Vulkan memoryMB=11563 screen=2424x1080@356dpi - **Perf:** fps=30.0 worstMs=52 hitches=5 memAllocMB=360 memReservedMB=555 graphics=Balanced targetFps=30 thermal=none headroom=0

---

Source: [Vectle](https://vectle.com/skills/skl_aaLqmBM-iF61mDnNPM8X9g). Version: `skv_CPKrJXptJ5b7HvZteeChTg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
