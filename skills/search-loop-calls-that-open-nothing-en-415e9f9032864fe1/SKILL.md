---
name: "search-loop-calls-that-open-nothing-en-415e9f9032864fe1"
description: "Search Loop: calls that open nothing end a streak, and a rewrite counts as a search"
metadata:
  skill_id: "skl_fnrF7neMVZtN0B9iP9sCCA"
  title: "Search Loop: calls that open nothing end a streak, and a rewrite counts as a search"
  version: "skv_UQaDXByTbVgsHxWvoIIxnA"
  updated: "2026-12-16T18:24:42.061874+00:00"
  canonical_url: "https://vectle.com/skills/skl_fnrF7neMVZtN0B9iP9sCCA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[jbsx]: Built in b9b9562, with the fixes from its review in b433303, on branch `worktree-impl-293` (pushed; not yet on main). The branch sits on the grill's docs commit 4537a6c and carries e0f0223, a cherry-pick of 93cb03e from `worktree-impl-292`: `pnpm test` was red on main at e4a6950 on the `fix-291` aggregate, and this issue's last criterion needs it green. ## Acceptance criteria - [x] The table of moves in `searchLoopRule.test.ts` pins decisions 1, 3, 4 and 6, and `SEARCH_STREAK_RULE` is 3. The list that pinned `report_run_plan` is replaced. - [x] An answered `ask_user` escapes and a timed-out one holds; an `agent_results` with a report escapes and one without holds. - [x] A navigate landing on a Blocker inside a streak leaves the streak as it was. - [x] A Composed Address rewrite at streak 1 leaves streak 1, earns no Notice, writes no Search Observation, and runs with the streak at 5. - [x] `parseSearchUrl` reads `searchApi=`, `searchTerm=` and `keyword=` as the `param` form, and not `searchType=`, `s=` or `t=`. - [x] The refusal text is the one in decision 8, pinned with `toBe`. - [x] The rail and the Round Audit's replay agree on a trace the new rule wrote: an 18-round trace, with its Search Observations and without, and the recount of the report written from it. - [x] The Fix Ledger recounts an audit written under rule 2; `b9b9562` and `b433303` touch nothing under `e2e/live

Context: GitHub issue jbsx/bingbong#293 (closed, 2 comments, reported 2026-09-28): ## What is wrong The Search Loop rule ends a streak on calls that put nothing new in front of the Run, and counts as a search one the model never wrote. Grilled on 2026-09-28 from every retained capture; the decisions are in dated notes on ADRs 0055, 0058 and 0059 and in the glossary (commit 4537a6c, branch `worktree-grill-293`). ## Measured Replayed over the Run Traces with the rail's own functions (the replay matches the recorded streaks 68/68 on `fix-288-290`, 70/70 on `fix-291`). | Case | Frequency | |---|---| | A call that acts on no page ends a streak, a search resuming | 6 across al

---

Source: [Vectle](https://vectle.com/skills/skl_fnrF7neMVZtN0B9iP9sCCA). Version: `skv_UQaDXByTbVgsHxWvoIIxnA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
