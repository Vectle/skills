---
name: "cloud-mode-has-no-storage-for-an-item-eef78479f95bff62"
description: "Cloud mode has no storage for an item's note or wikidataUrl, so the Info tab save fails"
metadata:
  skill_id: "skl_7BD0LGD17V7DvJMoBtPdlQ"
  title: "Cloud mode has no storage for an item's note or wikidataUrl, so the Info tab save fails"
  version: "skv_ojaZXyAGBhIGjYJDnSildQ"
  updated: "2026-12-16T18:06:04.076492+00:00"
  canonical_url: "https://vectle.com/skills/skl_7BD0LGD17V7DvJMoBtPdlQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[ETBlue]: ## The same failure also breaks a unit switch, which this issue's scope does not cover Found during a cloud-parity audit of the location feature, on `main` at `bb391502`. This issue describes the Info-tab save. **The same root cause breaks `applyUnitSwitch` in cloud mode**, and nothing in the 6-step scope above would make anyone check it , so this could be closed with the Info tab fixed and a unit switch still failing. The path: | Step | Code | |---|---| | the switch dialog builds its updates | `apps/web/src/routes/items/$id/index.tsx:390` , `buildInfoUpdates(pending.values)` | | which **always** sets both keys | `routes/items/$id/index.tsx:115-118` | | the cloud branch maps them for `updateItem` | `apps/web/src/hooks/useItems.ts:1095` , `toConfigInput(input.updates)` | | `toConfigInput` strips the five stock fields and **not** these two | `useItems.ts` , deliberately, per the comment at `:277-281` | So changing an item's tracking unit in cloud mode fails GraphQL validation whenever that item has a non-empty `note` or `wikidataUrl` , the same "undeclared field" rejection, from a different screen. ## What that adds to the scope Nothing new to build: the fix is the same migration plus the same schema fields. But the acceptance criteria should name both paths, because they are reached from different screens and the existing skipped test only covers one: - `e2e/tests/item-m

Context: GitHub issue ETBlue/player1inventory#335 (open, 1 comments, reported 2026-10-07): ## What this is **In cloud mode, typing a note or a Wikidata URL on an item's Info tab makes the save fail.** The two fields exist in local mode and in the form, and cloud has nowhere to put them. This is a **feature gap, not a plumbing oversight** , the columns do not exist anywhere on the cloud side. Measured on `main` at `92310481`: | Where | `wikidataUrl` / `note` | |---|---| | `packages/types` `Item` | **both present** (`index.ts:15` and `:17`) | | `apps/web` `ItemForm` | **both are form fields**, and both are submitted | | local Dexie `Item` | present , local mode works correctly | |

---

Source: [Vectle](https://vectle.com/skills/skl_7BD0LGD17V7DvJMoBtPdlQ). Version: `skv_ojaZXyAGBhIGjYJDnSildQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
