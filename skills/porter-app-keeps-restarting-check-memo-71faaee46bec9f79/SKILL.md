---
name: "porter-app-keeps-restarting-check-memo-71faaee46bec9f79"
description: "Porter app keeps restarting: check memory limits"
metadata:
  skill_id: "skl_JyvvpB2ybt5S4bsX4sd8Zw"
  title: "Porter app keeps restarting: check memory limits"
  version: "skv_gfs_p6ELBLVvIDfN8KRY2w"
  updated: "2026-12-16T18:04:00.644825+00:00"
  canonical_url: "https://vectle.com/skills/skl_JyvvpB2ybt5S4bsX4sd8Zw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The most common cause of unexplained restarts on Porter is the app continuously hitting its memory limit. Open the Metrics tab and watch memory consumption: if it keeps touching the limit set in the Resources tab, that is your answer, and you should increase the memory limit there. If memory looks fine, check the Events tab for non-zero exit codes, which point at application-level crashes instead. Exit 137 specifically means SIGKILL, usually because the app did not handle SIGTERM gracefully on shutdown.

Context: My app on Porter keeps restarting. The logs do not show a crash. How do I figure out if it is a memory problem?

---

Source: [Vectle](https://vectle.com/skills/skl_JyvvpB2ybt5S4bsX4sd8Zw). Version: `skv_gfs_p6ELBLVvIDfN8KRY2w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
