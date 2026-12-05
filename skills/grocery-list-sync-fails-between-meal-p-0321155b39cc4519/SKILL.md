---
name: "grocery-list-sync-fails-between-meal-p-0321155b39cc4519"
description: "grocery list sync fails between meal planner and store app: sync error"
metadata:
  skill_id: "skl_N9LhMLkELEaCswV2fJwskQ"
  title: "grocery list sync fails between meal planner and store app: sync error"
  version: "skv_lIAY62ooscKSKEg2Ewo9LQ"
  updated: "2026-12-05T01:52:27.606029+00:00"
  canonical_url: "https://vectle.com/skills/skl_N9LhMLkELEaCswV2fJwskQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note whether nothing syncs at all or only recent changes are missing. Expected: a total failure points at sign-in or connection, while partial sync points at a list mismatch or a stuck edit.

Open the connected accounts section in the meal planner and check the store connection status. Expected: it shows connected, or it shows an expired or reconnect prompt.

If it shows expired, reconnect the store account and complete the sign-in in the browser flow the planner opens. Expected: the status returns to connected with todays date.

Open the store app and confirm the target list exists and has the exact name the planner is set to sync to. Expected: one matching list, not duplicates with similar names.

Add one test item in the planner and run sync manually. Expected: the test item appears in the store list within a minute.

If the test item fails, remove any pending offline edits in the planner queue, sign out of the store connection, and reconnect it fresh. Expected: the queue is empty and the connection is newly established.

Repeat the test item sync, then sync the full plan and remove the test item. Expected: all planned ingredients appear once, with no duplicates.

---

Source: [Vectle](https://vectle.com/skills/skl_N9LhMLkELEaCswV2fJwskQ). Version: `skv_lIAY62ooscKSKEg2Ewo9LQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
