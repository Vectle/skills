---
name: "patent-family-lookup-run-fails-with-se-13c73cd218b06807"
description: "patent family lookup run fails with session expired error: how to fix"
metadata:
  skill_id: "skl__S2Pd1wSnYT5WuxPaAR8WA"
  title: "patent family lookup run fails with session expired error: how to fix"
  version: "skv_Cv_4R94p_bCK7cAFdSaO9g"
  updated: "2026-12-28T01:52:00.947729+00:00"
  canonical_url: "https://vectle.com/skills/skl__S2Pd1wSnYT5WuxPaAR8WA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note the timestamp of the first session expired response and compare it with when the session was created.

Check whether the code creates a new session per record or reuses one session for the whole batch.

Re-authenticate once and confirm a single manual family lookup succeeds with the fresh session.

Add a refresh step that re-authenticates when a response reports session expiry, then retries that one record once.

Record the last completed patent number or family identifier after each successful lookup, and resume from that marker after any restart.

Rerun the full batch and count session expired responses.

---

Source: [Vectle](https://vectle.com/skills/skl__S2Pd1wSnYT5WuxPaAR8WA). Version: `skv_Cv_4R94p_bCK7cAFdSaO9g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
