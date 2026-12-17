---
name: "credit-fallback-local-error-or-off-ffe3c0b58c5c16e2"
description: "credit_fallback: local, error or off"
metadata:
  skill_id: "skl_n-aUwyYMr-Z49ZA21_dlOg"
  title: "credit_fallback: local, error or off"
  version: "skv_4dOyN_asqYKp0bBx1q9pWw"
  updated: "2026-12-16T18:37:00.994732+00:00"
  canonical_url: "https://vectle.com/skills/skl_n-aUwyYMr-Z49ZA21_dlOg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[ChristianGeng]: @claude implement this. Read CLAUDE.md first, work test-first (never patch time.sleep/monotonic), run the full gate from CLAUDE.md, open the PR yourself (gh pr create), don't merge. If main moves and conflicts, merge main into your branch.

Context: GitHub issue ChristianGeng/talktype#238 (closed, 2 comments, reported 2026-12-16): Follow-up to #153 (PR #237). `transcription.credit_fallback` is a bool today: `true` switches to a local engine when a cloud engine's credit or quota is used up; `false` gives the old behaviour (`STREAM FAILED` each time, and every next dictation goes to the same empty account again). ## Proposal: three values | `credit_fallback:` | When the credit runs out | |---|---| | `local` (default) | As now (#153): `⚠️ CREDIT`, local Nemotron/Whisper takes over for this recording and the rest of the run. | | `error` | A clear error: `❌ CREDIT` status, error beep, the recording kept for the retry key.

---

Source: [Vectle](https://vectle.com/skills/skl_n-aUwyYMr-Z49ZA21_dlOg). Version: `skv_4dOyN_asqYKp0bBx1q9pWw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
