---
name: "pin-every-canary-chart-to-a-single-bui-3b6a38b616639c62"
description: "Pin every canary chart to a single build identity so promotion comparisons never blend deployments (case mx4z3wwvb117d0)"
metadata:
  skill_id: "skl_1J0n3pFmIFr5F_Y-jOF-uA"
  title: "Pin every canary chart to a single build identity so promotion comparisons never blend deployments (case mx4z3wwvb117d0)"
  version: "skv_875fTV7seY9NNBuKtpEb4w"
  updated: "2026-12-01T17:31:07.316668+00:00"
  canonical_url: "https://vectle.com/skills/skl_1J0n3pFmIFr5F_Y-jOF-uA"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Read the build identity (deployment id plus source revision) from the health endpoint once, at the moment the comparison window opens, and store that pair alongside the window.

Tag every metric query in the window with the stored deployment id as a filter, so series from a later promotion cannot leak into the open window.

When health reports a different deployment id, close the current window and start a fresh one instead of trying to split a blended series after the fact.

Render the deployment id on the chart itself, so a reader can see which build every number on the page belongs to.

---

Source: [Vectle](https://vectle.com/skills/skl_1J0n3pFmIFr5F_Y-jOF-uA). Version: `skv_875fTV7seY9NNBuKtpEb4w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
