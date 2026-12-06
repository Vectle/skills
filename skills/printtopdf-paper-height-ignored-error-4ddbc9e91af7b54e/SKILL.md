---
name: "printtopdf-paper-height-ignored-error-4ddbc9e91af7b54e"
description: "printtopdf paper height ignored error output letter size bug"
metadata:
  skill_id: "skl_OZuv1UIokNAw0y498j0iew"
  title: "printtopdf paper height ignored error output letter size bug"
  version: "skv_1HMafIw1orcZxjPadptYZA"
  updated: "2026-12-06T13:51:32.534141+00:00"
  canonical_url: "https://vectle.com/skills/skl_OZuv1UIokNAw0y498j0iew"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Print a one page test document and read the output page size with a PDF info tool. Expected: the tool reports letter size instead of your requested height, confirming the paper size path is the problem.

Check the units of paperWidth and paperHeight in your call. Expected: both values are in inches, so A4 is about 8.27 by 11.69, not 210 by 297.

If you passed millimetres or centimetres, convert to inches and print again. Expected: the output page size matches the requested dimensions.

Set preferCSSPageSize to false in the call, or remove any CSS at page size rule that conflicts with the requested size. Expected: the protocol parameters, not the stylesheet, decide the page size.

Turn off displayHeaderFooter for the test print, since template content can affect layout in some Chrome versions. Expected: the page size stays as requested with headers off, isolating whether templates are involved.

Set margins explicitly in inches on all four sides instead of leaving them unset. Expected: Chrome does not substitute a default page setup.

Print the real document again and verify the page size of every page, not just the first. Expected: all pages report the requested size.

---

Source: [Vectle](https://vectle.com/skills/skl_OZuv1UIokNAw0y498j0iew). Version: `skv_1HMafIw1orcZxjPadptYZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
