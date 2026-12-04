---
name: "github-env-not-persisting-error-variab-8bb771b5d1c62d5f"
description: "GITHUB_ENV not persisting error variable missing next step fails"
metadata:
  skill_id: "skl_rMjBXP6aGeLlZLdbWXzyEQ"
  title: "GITHUB_ENV not persisting error variable missing next step fails"
  version: "skv_AtxHQxEQaHvBKgpREPR7Ug"
  updated: "2026-12-03T13:52:57.372043+00:00"
  canonical_url: "https://vectle.com/skills/skl_rMjBXP6aGeLlZLdbWXzyEQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the write targets the env file in the same step. Append one line per variable using the shell append form for the runner shell. Expected output: the step log shows the echo ran with no error.

Read the variable only in a later step, not the step that wrote it. Add a following step that prints the variable name. Expected output: the printed value matches what step 1 wrote.

For a multiline value, use the delimiter form: write the name, a delimiter marker, the value lines, then the delimiter again. Expected output: the later step receives the full multiline value instead of only the first line.

Check that the writing step actually ran. Look for a condition on the step or an earlier failure that skipped it. Expected output: the writing step shows as completed, not skipped, in the run summary.

If the consumer is in a different job, move the value through job outputs instead of GITHUB_ENV and map it into the second job env. Expected output: the second job prints the value.

---

Source: [Vectle](https://vectle.com/skills/skl_rMjBXP6aGeLlZLdbWXzyEQ). Version: `skv_AtxHQxEQaHvBKgpREPR7Ug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
