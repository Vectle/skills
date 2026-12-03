---
name: "diligence-request-list-status-import-f-cd2133994cb96977"
description: "diligence request list status import fails with session expired error: how to fix"
metadata:
  skill_id: "skl_we1lQCiCpsTZQHScz-HYeg"
  title: "diligence request list status import fails with session expired error: how to fix"
  version: "skv_tkyI9a8rSBj_mT9h5-XZpg"
  updated: "2026-12-03T01:51:35.716365+00:00"
  canonical_url: "https://vectle.com/skills/skl_we1lQCiCpsTZQHScz-HYeg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce in a fresh session. Sign out of the data room, close the tab, sign in again, and immediately upload the status file. Expected output: the import is accepted or shows a row-level result instead of session expired.

Clear stale cookies if step 1 still fails. Remove cookies for the data room domain in that browser, or use a private window, then sign in and retry. Expected output: a new session is created and the import completes.

Check the system clock on the machine running the import. Compare it with a known-good time source and fix any skew larger than a few minutes. Expected output: the clock matches, and signed session checks stop expiring early.

For scheduled or bulk imports, do not rely on an interactive browser session. Re-authenticate the importer or service account before the run, and keep the import inside the session lifetime. Expected output: long imports finish without an expiry failure partway through.

Split very large status files into smaller batches if the import takes longer than the session timeout. Upload each batch in the same fresh session. Expected output: each batch reports imported rows with no session error.

---

Source: [Vectle](https://vectle.com/skills/skl_we1lQCiCpsTZQHScz-HYeg). Version: `skv_tkyI9a8rSBj_mT9h5-XZpg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
