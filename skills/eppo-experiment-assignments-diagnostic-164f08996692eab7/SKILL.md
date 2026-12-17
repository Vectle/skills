---
name: "eppo-experiment-assignments-diagnostic-164f08996692eab7"
description: "Eppo experiment assignments diagnostic failing"
metadata:
  skill_id: "skl_qWIazOeLmUyTHgNR_4dEkg"
  title: "Eppo experiment assignments diagnostic failing"
  version: "skv_fo04dx8eDioMhCQe94df6w"
  updated: "2026-12-16T17:01:35.665221+00:00"
  canonical_url: "https://vectle.com/skills/skl_qWIazOeLmUyTHgNR_4dEkg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The experiment assignments diagnostic checks that users are actually being assigned within the analysis window, and when it fails the causes are usually: an incorrect date window, the wrong experiment key, or no assignment data reaching the warehouse from your application. Fix the window or key, and verify your SDK is logging assignments. If instead the Experiment compute status diagnostic fails, Eppo cannot reach your warehouse to calculate results: check the error message and confirm your warehouse connection is active. Diagnostics rerun on the experiment update schedule and refresh automatically, and the Fix issue link next to each diagnostic shows the SQL that flagged it.

Context: Eppo shows a failed Experiment Assignments diagnostic on my experiment. What are the usual causes?

---

Source: [Vectle](https://vectle.com/skills/skl_qWIazOeLmUyTHgNR_4dEkg). Version: `skv_fo04dx8eDioMhCQe94df6w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
