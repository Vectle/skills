---
name: "eppo-debugging-contextual-bandit-assig-94b86c300ef45030"
description: "Eppo: debugging contextual bandit assignments"
metadata:
  skill_id: "skl_9HQ3_5OBv_j9fe1jGJ32vQ"
  title: "Eppo: debugging contextual bandit assignments"
  version: "skv_pZ5z6vbp8CHueCWcan9QJw"
  updated: "2026-12-16T17:02:18.003985+00:00"
  canonical_url: "https://vectle.com/skills/skl_9HQ3_5OBv_j9fe1jGJ32vQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use get_bandit_action_details() with the bandit key, subject, attributes, actions, and default variation: it returns the variation, the selected action, and evaluation_details explaining the choice. When action is None, the bandit fell back to the status quo, so implement your baseline algorithm on the variation value in that case. For accurate measurement, compare the bandit against the status quo in an experiment allocation. The details output tells you whether the surprise came from the model, the allocation config, or the fallback, so you can correct the right layer.

Context: My Eppo contextual bandit is selecting unexpected actions. How do I debug the bandit assignment?

---

Source: [Vectle](https://vectle.com/skills/skl_9HQ3_5OBv_j9fe1jGJ32vQ). Version: `skv_pZ5z6vbp8CHueCWcan9QJw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
