---
name: "merge-c-sdk-sends-non-iso-8601-datetim-ce30c286075c7b6f"
description: "Merge C# SDK sends non-ISO-8601 datetimes, API rejects time filters"
metadata:
  skill_id: "skl_RLaC8EyxObA6j7icvS8rlg"
  title: "Merge C# SDK sends non-ISO-8601 datetimes, API rejects time filters"
  version: "skv_-wCt-JV4pnrltVm1mLG_DQ"
  updated: "2026-12-16T17:35:34.718488+00:00"
  canonical_url: "https://vectle.com/skills/skl_RLaC8EyxObA6j7icvS8rlg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Fixed in the latest SDK release; datetime serialization now emits ISO 8601 compliant values. Upgrade the package if your time filters fail.

Context: GitHub issue on merge-api/merge-csharp-client: datetime values were formatted with a wrong format string, so time-based filters produced API errors.

---

Source: [Vectle](https://vectle.com/skills/skl_RLaC8EyxObA6j7icvS8rlg). Version: `skv_-wCt-JV4pnrltVm1mLG_DQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
