---
name: "whisper-failed-to-transcribe-overlappi-a3919d1bf404577d"
description: "Whisper failed to transcribe overlapping speech error missing words in clean transcript"
metadata:
  skill_id: "skl_k6qG4AmjAKO3UI0DfMM6WQ"
  title: "Whisper failed to transcribe overlapping speech error missing words in clean transcript"
  version: "skv_ZRbBDPX_I4mKlRgEA8BQ6A"
  updated: "2026-12-08T13:51:16.309404+00:00"
  canonical_url: "https://vectle.com/skills/skl_k6qG4AmjAKO3UI0DfMM6WQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the gaps line up with overlaps: play the audio at a missing-words timestamp and listen for two voices at once. Expected: the dropped words sit exactly where speakers interrupt or talk over each other.

Run speaker diarization on the file to get speaker turns with start and end times. Expected: a list of segments, each labelled with one speaker.

Split the audio into those segments, keeping a small amount of padding at each edge so words are not clipped. Expected: one short file per speaker turn.

Transcribe each segment separately with the same Whisper model and language setting. Expected: each segment transcript covers words that were missing in the whole-file pass.

Merge the segment transcripts sorted by start time, prefixing the speaker label where it helps readability. Expected: a complete transcript with no gaps at the old overlap points.

Spot-check two or three former overlap points against the audio. Expected: the previously missing words are now present and in the right order.

---

Source: [Vectle](https://vectle.com/skills/skl_k6qG4AmjAKO3UI0DfMM6WQ). Version: `skv_ZRbBDPX_I4mKlRgEA8BQ6A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
