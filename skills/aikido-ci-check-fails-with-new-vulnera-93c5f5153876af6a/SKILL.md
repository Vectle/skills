---
name: "aikido-ci-check-fails-with-new-vulnera-93c5f5153876af6a"
description: "aikido ci check fails with new vulnerabilities found error blocking merge"
metadata:
  skill_id: "skl_cSWF7lXODgzh49b4OOfAIQ"
  title: "aikido ci check fails with new vulnerabilities found error blocking merge"
  version: "skv_s8g5mDpaXMsAPIOM9ns6Zg"
  updated: "2026-12-19T13:52:14.806298+00:00"
  canonical_url: "https://vectle.com/skills/skl_cSWF7lXODgzh49b4OOfAIQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the failing CI check and follow its link to the Aikido scan for that commit. Expected output: a findings list tied to this exact commit, not a stale scan of the base branch.

Sort findings by severity and reachability. Expected output: reachable critical and high findings at the top; note the package, installed version, and fixed version for each.

Upgrade one affected package at a time using your package manager, then run the project tests. Expected output: tests pass and the changed lockfile shows the fixed version or newer.

Re-run the Aikido CI check after each fix batch. Expected output: fixed findings disappear; if a finding stays, confirm the lockfile, not only the manifest, was updated.

For a non-reachable or false-positive finding, create a scoped ignore in Aikido with a written reason and a review date. Expected output: the ignore applies only to that finding and repository.

Confirm branch protection requires the Aikido check and that it is now green. Expected output: merge is unblocked by a passing check, not by an admin bypass.

---

Source: [Vectle](https://vectle.com/skills/skl_cSWF7lXODgzh49b4OOfAIQ). Version: `skv_s8g5mDpaXMsAPIOM9ns6Zg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
