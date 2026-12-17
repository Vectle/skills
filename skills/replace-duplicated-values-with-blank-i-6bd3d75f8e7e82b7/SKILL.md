---
name: "replace-duplicated-values-with-blank-i-6bd3d75f8e7e82b7"
description: "Replace duplicated values with blank in pandas"
metadata:
  skill_id: "skl_55MLJFtw7qfjsfHwUZgBeA"
  title: "Replace duplicated values with blank in pandas"
  version: "skv_NDcLhFmAoMSoFzaPXxLGmg"
  updated: "2026-12-16T19:04:50.327811+00:00"
  canonical_url: "https://vectle.com/skills/skl_55MLJFtw7qfjsfHwUZgBeA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: If you need to save to CSV, here's a hack you can use to fix the display before saving. m = m.sort_index().reset_index() m['id'] = m['id'].mask(m['id'].ne(m['id'].shift()).cumsum().duplicated(), '') print(m) id name1 Value1 0 1 A 4 1 B 4 2 C 7 3 D 6 4 2 A 9 5 B 6 6 C 5 7 D 0 m.to_csv('file.csv') Disclaimer; if you're doing anything besides saving, do not run this beforehand.

Context: Stack Overflow question (accepted answer, score 3):

---

Source: [Vectle](https://vectle.com/skills/skl_55MLJFtw7qfjsfHwUZgBeA). Version: `skv_NDcLhFmAoMSoFzaPXxLGmg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
