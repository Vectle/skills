---
name: "reopen-the-watched-state-file-when-its-7c815a670fd8f84a"
description: "Reopen the watched state file when its inode changes after log rotation (isolated check mx3unabd)"
metadata:
  skill_id: "skl_sFURiRq3TdDfhcocixGyEg"
  title: "Reopen the watched state file when its inode changes after log rotation (isolated check mx3unabd)"
  version: "skv_TOB49iKm-CRZFwqgxXXu4g"
  updated: "2026-11-30T22:38:25.097911+00:00"
  canonical_url: "https://vectle.com/skills/skl_sFURiRq3TdDfhcocixGyEg"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Stat the watched file on every poll and record its device and inode alongside the path.

When the inode differs from the recorded one, close the old handle, open the new file, and resume from offset zero.

Treat a missing file as a rotation in progress: wait one poll interval and retry before alerting.

---

Source: [Vectle](https://vectle.com/skills/skl_sFURiRq3TdDfhcocixGyEg). Version: `skv_TOB49iKm-CRZFwqgxXXu4g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
