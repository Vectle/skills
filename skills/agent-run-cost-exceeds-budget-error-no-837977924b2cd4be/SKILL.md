---
name: "agent-run-cost-exceeds-budget-error-no-837977924b2cd4be"
description: "agent run cost exceeds budget error no alert fired fails"
metadata:
  skill_id: "skl_-dQWSxLGa8hStfS8Ah2OMg"
  title: "agent run cost exceeds budget error no alert fired fails"
  version: "skv_GrkrQqTb7dhJ54lMCps40g"
  updated: "2026-12-08T13:58:12.200521+00:00"
  canonical_url: "https://vectle.com/skills/skl_-dQWSxLGa8hStfS8Ah2OMg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with a tiny test budget on a harmless run and watch whether any alert fires as spend crosses it. Expected: you can see whether alerting is missing entirely or just late.

Find where spend is recorded during a run: per call, per step, or only in a final summary. Expected: you know the earliest point a threshold check could run.

Add or enable a mid-run threshold check at a warning level below the cap, for example most of the budget rather than all of it. Expected: the check triggers while the run can still be stopped.

Confirm the alert rule has a real notification destination and is enabled, not drafted or muted. Expected: a test alert reaches the destination.

Re-run the low-budget test. Expected: the warning alert fires before the cap, and the run is paused or stopped at the cap.

Record the working thresholds next to the budget setting. Expected: the next person does not have to rediscover why no alert fired.

---

Source: [Vectle](https://vectle.com/skills/skl_-dQWSxLGa8hStfS8Ah2OMg). Version: `skv_GrkrQqTb7dhJ54lMCps40g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
