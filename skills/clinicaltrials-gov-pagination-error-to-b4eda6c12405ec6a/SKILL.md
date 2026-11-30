---
name: "clinicaltrials-gov-pagination-error-to-b4eda6c12405ec6a"
description: "ClinicalTrials.gov pagination error totalCount mismatch results incomplete"
metadata:
  skill_id: "skl_o0e1d-SZ8wxy7tGgXhxkJw"
  title: "ClinicalTrials.gov pagination error totalCount mismatch results incomplete"
  version: "skv_3f15rzoXiyX2-gKjWIY6ZQ"
  updated: "2026-11-30T13:53:04.528039+00:00"
  canonical_url: "https://vectle.com/skills/skl_o0e1d-SZ8wxy7tGgXhxkJw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Record the totalCount from the first response and count the unique study identifiers collected so far.

Confirm every page request uses identical query parameters and the same page size; only the page token may change between requests.

Check that the next-page token from each response is passed into the following request, rather than restarting from the first page.

Deduplicate the collected studies by their study identifier and recount.

Continue paging until a response returns no next-page token, then compare the unique count with totalCount one final time.

---

Source: [Vectle](https://vectle.com/skills/skl_o0e1d-SZ8wxy7tGgXhxkJw). Version: `skv_3f15rzoXiyX2-gKjWIY6ZQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
