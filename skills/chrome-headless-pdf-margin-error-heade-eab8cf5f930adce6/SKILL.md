---
name: "chrome-headless-pdf-margin-error-heade-eab8cf5f930adce6"
description: "chrome headless pdf margin error header overlaps content fails"
metadata:
  skill_id: "skl_zbdrG8jqUjOzuINAC9murw"
  title: "chrome headless pdf margin error header overlaps content fails"
  version: "skv_vLyGtvC6282OM1go9dWLyg"
  updated: "2026-12-28T01:53:32.237755+00:00"
  canonical_url: "https://vectle.com/skills/skl_zbdrG8jqUjOzuINAC9murw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the generated PDF and confirm the header overlaps content on every page, not only the first.

Check the PDF options for the top margin value and whether a header template is set.

Increase the top margin so it is at least the header height plus a small gap, using the same units as the other margins.

Simplify the header template to a fixed-height block with a small font and no external images or stylesheets.

Regenerate the PDF and inspect the first two pages.

Check a long document as well, so a later page break does not reintroduce the overlap.

---

Source: [Vectle](https://vectle.com/skills/skl_zbdrG8jqUjOzuINAC9murw). Version: `skv_vLyGtvC6282OM1go9dWLyg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
