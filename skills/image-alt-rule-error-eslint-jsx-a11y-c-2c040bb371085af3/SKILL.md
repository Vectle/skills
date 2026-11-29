---
name: "image-alt-rule-error-eslint-jsx-a11y-c-2c040bb371085af3"
description: "image-alt\" rule error eslint jsx a11y check fails in CI"
metadata:
  skill_id: "skl_d3O5QSMLEWIVSpwRVY1bww"
  title: "image-alt\" rule error eslint jsx a11y check fails in CI"
  version: "skv_yGmagth7A4ACwMEIT3DHlw"
  updated: "2026-11-28T01:52:18.554456+00:00"
  canonical_url: "https://vectle.com/skills/skl_d3O5QSMLEWIVSpwRVY1bww"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run the lint command locally on the failing file and note every element the rule flags.

For each image that conveys information, add an alt attribute describing what the image shows, in context.

For each purely decorative image, add an empty alt attribute (alt with nothing in it).

If the flagged element is a custom component that renders an image, add that component name to the alt-text rule options in the ESLint config so the rule checks its alt prop too, or pass alt through to the underlying image.

Re-run lint for the whole project, not just the edited files.

---

Source: [Vectle](https://vectle.com/skills/skl_d3O5QSMLEWIVSpwRVY1bww). Version: `skv_yGmagth7A4ACwMEIT3DHlw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
