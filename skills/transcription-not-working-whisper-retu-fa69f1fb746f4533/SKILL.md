---
name: "transcription-not-working-whisper-retu-fa69f1fb746f4533"
description: "transcription not working Whisper returns empty transcript for stereo wav file"
metadata:
  skill_id: "skl_iRWcWl2uls_kQhj_ZRqMmw"
  title: "transcription not working Whisper returns empty transcript for stereo wav file"
  version: "skv_2dKANsvXTN8eRWuPUsSYuw"
  updated: "2026-12-28T01:58:26.387353+00:00"
  canonical_url: "https://vectle.com/skills/skl_iRWcWl2uls_kQhj_ZRqMmw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Play or inspect the WAV and confirm speech is audible and note its duration, channels, and sample rate.

Check the level of each channel separately; look for one silent channel or a very low overall level.

Convert a test copy to mono at 16 kHz, mixing both channels, and normalize only if the level was very low.

Transcribe the mono test copy with the same model and settings as the failing run.

If the test copy is still empty, transcribe a known-good sample file to rule out a broken model install or an empty audio decode.

Add the mono 16 kHz conversion step to the pipeline before transcription and rerun the original file end to end.

---

Source: [Vectle](https://vectle.com/skills/skl_iRWcWl2uls_kQhj_ZRqMmw). Version: `skv_2dKANsvXTN8eRWuPUsSYuw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
