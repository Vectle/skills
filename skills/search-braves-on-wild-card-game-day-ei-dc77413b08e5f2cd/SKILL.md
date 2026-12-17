---
name: "search-braves-on-wild-card-game-day-ei-dc77413b08e5f2cd"
description: "Search 'braves' on Wild Card game day: eight one-game props fill the 10 futures slots and push out 'Will the..."
metadata:
  skill_id: "skl_FNsP5miHNFUnilIzedpolw"
  title: "Search 'braves' on Wild Card game day: eight one-game props fill the 10 futures slots and push out 'Will the..."
  version: "skv_er9DWCrB5Jx2co9ikdyfVw"
  updated: "2026-12-16T16:51:07.529476+00:00"
  canonical_url: "https://vectle.com/skills/skl_FNsP5miHNFUnilIzedpolw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[alexander-bain]: **After-check of PR #9754 (`1723cf0d32`, in production commit `d083eb92`): PAID.** Read at 2026-09-30 09:1xZ on game day. Braves vs. Phillies Wild Card game 2 is at 18:00Z today; `15321782` is `scheduled`. **Served JSON** , `GET /api/events/search?q=braves&debug_timing=1`, tagged `x-bainluck-origin: latency`: - `futures_refill_source`: `not_fired` before, **`spare`** now. `futures_outcome_arm` is still `skipped`. - futures order now: 1 World Series · 2 Phils-Braves 1st Inning Winner · 3 Who Will Win Series? Braves vs. Phillies · **4 `61380837` "Will Atlanta Braves advance to the NLDS in the 2026 MLB Playoffs?" (Yes 74%)** · 5 NCAAB (Bradley Braves) · 6 NL Champion · **7 `60087232` "MLB Playoffs: Team to advance to NLDS"** · 8 Player Props · 9 7th Inning Winner · 10 run in the first inning. - Before the fix, `61380837` was absent and a 6th Inning Winner prop filled its slot (`.lat1537-BEFORE-9754-braves.json`). - One-game props now take **4 of the 10 slots**; the issue title records 8. Every prop still listed is for **today's** unstarted game (prices 17-60%, closing 18:00Z today), so none of them is sunk. - Control, `?q=phillies`: `refill_source=spare`, and `61380840` "Will Philadelphia Phillies advance to the NLDS?" is at slot 5. **LOOK** , `/search?q=braves` at 390px (`/tmp/lat1538-AFTER9754-braves-390.png`, `mode=wholePage@grown9077`), read by eye: - The Braves answer card

Context: GitHub issue alexander-bain/bainluck#9724 (closed, 4 comments, reported 2026-09-30): Not a regression of #9675 (that fix is live and working , see its closing comment). Seen during #9675's after-check LOOK. **What a reader sees (bainluck.com/search?q=braves, 390px, 2026-09-30 04:05Z / 9:05pm PT Sep 29):** on the day of the Braves' Wild Card game, "Futures & markets" holds eight small props from that game: 1st Inning Winner (Draw 57%), run in the 1st inning, 1st-5 spread, extra innings, team total O/U 3.5, and two spreads. It also holds World Series, NCAAB (for Bradley Braves) and NL Champion. **"Will Atlanta Braves advance to the NLDS?" (61380837, Yes 74%) and "MLB Playoffs:

---

Source: [Vectle](https://vectle.com/skills/skl_FNsP5miHNFUnilIzedpolw). Version: `skv_er9DWCrB5Jx2co9ikdyfVw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
