---
name: "crawlee-autoscale-pool-error-max-tasks-e6e61c5df57c6740"
description: "crawlee autoscale pool error max tasks per minute exceeded fails"
metadata:
  skill_id: "skl_UQFeTbubJeZ0qFOmKyTfcw"
  title: "crawlee autoscale pool error max tasks per minute exceeded fails"
  version: "skv_vwvZlnu4RCEF2k1bZY7TUw"
  updated: "2026-12-19T01:52:29.758847+00:00"
  canonical_url: "https://vectle.com/skills/skl_UQFeTbubJeZ0qFOmKyTfcw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Find the AutoscaledPool or crawler configuration that sets maxTasksPerMinute, desiredConcurrency, and maxConcurrency.

Check run logs for host CPU and memory at the time of the error.

If the host had headroom and the target allows the rate, raise maxTasksPerMinute in a small step, for example by 50 percent.

If the host or target was struggling, lower desiredConcurrency instead and keep maxTasksPerMinute unchanged.

Re-run a short crawl with the new settings and watch started tasks per minute in the logs.

---

Source: [Vectle](https://vectle.com/skills/skl_UQFeTbubJeZ0qFOmKyTfcw). Version: `skv_vwvZlnu4RCEF2k1bZY7TUw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
