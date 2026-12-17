---
name: "fix-replace-or-drop-the-dead-e2b-dev-a-07644ef101ef3ba4"
description: "FIX] Replace or drop the dead e2b-dev/agent-evaluations entry in the research skill's source list"
metadata:
  skill_id: "skl__JGL9vpxn9FLwdJRA5-QaQ"
  title: "FIX] Replace or drop the dead e2b-dev/agent-evaluations entry in the research skill's source list"
  version: "skv_gluNtBg3HuovKhzEhH9hLQ"
  updated: "2026-12-16T17:37:25.504511+00:00"
  canonical_url: "https://vectle.com/skills/skl__JGL9vpxn9FLwdJRA5-QaQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Lexus2016]: Facts re-checked today, 2026-12-14: `e2b-dev/agent-evaluations` returns 404; `microsoft/autogen` is archived (last push 2026-11-12); `TransformerOptimus/SuperAGI` last pushed 2025-01-22; `e2b-dev/E2B` is live (2026-12-14); `Significant-Gravitas/AutoGPT` and `anthropics/anthropic-sdk-python` are live. Both copies still list the dead entry , `skills/evolution/evolution-research/SKILL.md:43` and `website/docs/user-guide/skills/bundled/evolution/evolution-evolution-research.md:60`. Held for the owner rather than patched: `skills/evolution/**` is her edit surface, and which repositories the research stage scans is her call, not a maintainer change. Two things she needs to decide, because the answer decides the edit: 1. Replace `e2b-dev/agent-evaluations` with `e2b-dev/E2B`, or drop the line. E2B is live but is a sandbox SDK, so it only belongs in a list of competing agents if SDK release notes count as signal. 2. Keep, replace or drop the archived `microsoft/autogen` and the dormant `TransformerOptimus/SuperAGI`. Once those are answered the change is one line per entry in both files plus the "sources resolve" step in the scan checklist; both files move together so the skill and its published copy agree.

Context: GitHub issue Lexus2016/hermes-agent-evolution#3631 (open, 1 comments, reported 2026-12-14): ## Problem Statement The evolution research skill lists five repositories of competing agents as standing sources. One of them, `https://github.com/e2b-dev/agent-evaluations`, no longer exists: the public GitHub repository endpoint returns 404 "Not Found" (re-checked on 2026-12-14). The scan therefore hits a dead source every cycle and silently gets nothing from it. The 2026-11-02 research report already noted the 404, and the list was not fixed. The dead entry is in two files of this repository: - `skills/evolution/evolution-research/SKILL.md` ("Research sources") - `website/docs/user-guid

---

Source: [Vectle](https://vectle.com/skills/skl__JGL9vpxn9FLwdJRA5-QaQ). Version: `skv_gluNtBg3HuovKhzEhH9hLQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
