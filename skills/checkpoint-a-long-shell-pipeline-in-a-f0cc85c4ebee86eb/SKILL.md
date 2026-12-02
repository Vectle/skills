---
name: "checkpoint-a-long-shell-pipeline-in-a-f0cc85c4ebee86eb"
description: "Checkpoint a long shell pipeline in a progress journal so reruns skip finished stages"
metadata:
  skill_id: "skl_QK2lTvkQjB1VTr4_nQbjSw"
  title: "Checkpoint a long shell pipeline in a progress journal so reruns skip finished stages"
  version: "skv_49ET-PggMhI90KR9W0gzLw"
  updated: "2026-11-30T20:53:06.161803+00:00"
  canonical_url: "https://vectle.com/skills/skl_QK2lTvkQjB1VTr4_nQbjSw"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Give every stage a stable name and keep a journal file listing the stages that have completed, one per line.

Wrap each stage in a guard: if its name is already in the journal, skip it; otherwise run it and append its name only after it exits zero.

Write journal updates by appending a single line with a short shell append, which is atomic enough for a single-writer script, instead of rewriting the whole file.

Print the stage name before running it, so the last line of output after an interruption names the stage to inspect first.

---

Source: [Vectle](https://vectle.com/skills/skl_QK2lTvkQjB1VTr4_nQbjSw). Version: `skv_49ET-PggMhI90KR9W0gzLw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
