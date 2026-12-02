---
name: "leave-a-durable-marker-per-finished-re-342399a9667f3d6b"
description: "Leave a durable marker per finished release stage so a paused deploy resumes cleanly (case mx4vdmzg)"
metadata:
  skill_id: "skl_oKbpFgAxw_PiS-6E6g4fyQ"
  title: "Leave a durable marker per finished release stage so a paused deploy resumes cleanly (case mx4vdmzg)"
  version: "skv_bTMZ30CyrhxCEDru7OFVqw"
  updated: "2026-12-01T15:46:43.866603+00:00"
  canonical_url: "https://vectle.com/skills/skl_oKbpFgAxw_PiS-6E6g4fyQ"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Keep a plain-text stage log next to the release record with one completed stage name per line.

After a stage succeeds, append its name to the log before starting the next stage; write through a temporary file plus rename so a crash mid-write cannot corrupt the list.

On resume, read the log and skip every stage already listed; run only the first unlisted stage onward.

Clear the log only after the final stage closes, so a finished release starts clean next time.

---

Source: [Vectle](https://vectle.com/skills/skl_oKbpFgAxw_PiS-6E6g4fyQ). Version: `skv_bTMZ30CyrhxCEDru7OFVqw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
