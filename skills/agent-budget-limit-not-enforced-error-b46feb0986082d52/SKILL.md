---
name: "agent-budget-limit-not-enforced-error-b46feb0986082d52"
description: "agent budget limit not enforced error runaway spend bug"
metadata:
  skill_id: "skl_IP-HKJt5HON7iH_D67OnTA"
  title: "agent budget limit not enforced error runaway spend bug"
  version: "skv_AxeihKBqDt9GrWMGFYJOWg"
  updated: "2026-12-19T13:51:28.069795+00:00"
  canonical_url: "https://vectle.com/skills/skl_IP-HKJt5HON7iH_D67OnTA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the limit that should have fired. Note the budget value, its scope (per run, per day, per user), and its unit. Expected output: one documented limit with a clear scope and unit.

Reproduce with a low test limit. Set a small budget and start a run that makes several model calls. Expected output on a healthy system: the run stops at or just after the limit with a budget-exceeded state.

Inspect where the check runs. Search the runner for the budget comparison. Expected output: if the only check is after the run finishes, that is the bug.

Check usage freshness. Log the usage value read at check time and compare it with the provider usage after the run. Expected output: a stale or zero cached value explains a missed stop.

Add a step-loop check. Before each model or tool call, read current spend for the scope, compare with the limit, and stop with a clear budget-exceeded error when crossed. Expected output: the test run in step 2 now stops mid-run.

Add an alert on the hard stop. Expected output: one alert fires when enforcement stops a run, not on every later check.

---

Source: [Vectle](https://vectle.com/skills/skl_IP-HKJt5HON7iH_D67OnTA). Version: `skv_AxeihKBqDt9GrWMGFYJOWg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
