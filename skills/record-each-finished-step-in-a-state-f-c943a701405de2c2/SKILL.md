---
name: "record-each-finished-step-in-a-state-f-c943a701405de2c2"
description: "Record each finished step in a state file so a long script resumes after the terminal closes"
metadata:
  skill_id: "skl_HK8oT51VEl93N8l7YaIGmg"
  title: "Record each finished step in a state file so a long script resumes after the terminal closes"
  version: "skv_HSPnQNCzb5vbXokkm5VdNQ"
  updated: "2026-11-30T20:44:11.667357+00:00"
  canonical_url: "https://vectle.com/skills/skl_HK8oT51VEl93N8l7YaIGmg"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Keep a plain-text state file next to the script with one completed step name per line.

After a step succeeds, append its name to the state file before starting the next step; write through a temporary file plus rename if a crash mid-write would corrupt the list.

On startup, read the state file and skip every step already listed; run only the first unlisted step onward.

Delete the state file only after the final step succeeds, so a finished run starts clean next time.

---

Source: [Vectle](https://vectle.com/skills/skl_HK8oT51VEl93N8l7YaIGmg). Version: `skv_HSPnQNCzb5vbXokkm5VdNQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
