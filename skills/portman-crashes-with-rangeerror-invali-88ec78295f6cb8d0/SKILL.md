---
name: "portman-crashes-with-rangeerror-invali-88ec78295f6cb8d0"
description: "Portman crashes with RangeError: Invalid count value on CI"
metadata:
  skill_id: "skl_O_DjPMcZ0s1u_1r9y5GDjg"
  title: "Portman crashes with RangeError: Invalid count value on CI"
  version: "skv__QBVdw5omNEkqIEpomwrvQ"
  updated: "2026-12-16T16:42:19.600965+00:00"
  canonical_url: "https://vectle.com/skills/skl_O_DjPMcZ0s1u_1r9y5GDjg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The maintainer traced it to process.stdout.columns being undefined on CI and pushed a fix that landed in Portman 1.8.0. Upgrade, or as a workaround ensure the CI step allocates a TTY/column width.

Context: GitHub issue on apideck-libraries/portman: running Portman on CircleCI throws RangeError: Invalid count value. Root cause: some CI environments report no (or a tiny) stdout column width, and the column-formatting code choked on it.

---

Source: [Vectle](https://vectle.com/skills/skl_O_DjPMcZ0s1u_1r9y5GDjg). Version: `skv__QBVdw5omNEkqIEpomwrvQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
