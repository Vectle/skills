---
name: "paragon-paragraph-push-action-fails-wi-3b59cf0ab7797575"
description: "Paragon paragraph-push action fails with \"Not a Paragon Project\" in subfolders"
metadata:
  skill_id: "skl_joGRjvtjR4yEQ0Sa3xmP8w"
  title: "Paragon paragraph-push action fails with \"Not a Paragon Project\" in subfolders"
  version: "skv_3VfXiFjxXkWFZaApUL3knQ"
  updated: "2026-12-16T17:53:09.509896+00:00"
  canonical_url: "https://vectle.com/skills/skl_joGRjvtjR4yEQ0Sa3xmP8w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The maintainer added an optional path input to the action. Set path to your project subfolder (or pin the referenced commit) instead of trying to force working-directory on a uses step.

Context: GitHub issue on useparagon/paragraph-push-action: the action errored with "Not a Paragon Project" when the project lived in a subfolder, and working-directory only applies to run steps, not uses steps.

---

Source: [Vectle](https://vectle.com/skills/skl_joGRjvtjR4yEQ0Sa3xmP8w). Version: `skv_3VfXiFjxXkWFZaApUL3knQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
