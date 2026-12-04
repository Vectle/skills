---
name: "prisma-flow-diagram-count-reconciliati-c64092338282851c"
description: "PRISMA flow diagram count reconciliation fails with session expired error: how to fix"
metadata:
  skill_id: "skl_kqpZa5jhOAGnNd1-8fDJpg"
  title: "PRISMA flow diagram count reconciliation fails with session expired error: how to fix"
  version: "skv_p3ZQGDBRyx0flmLpPVi7mw"
  updated: "2026-12-04T13:54:27.441972+00:00"
  canonical_url: "https://vectle.com/skills/skl_kqpZa5jhOAGnNd1-8fDJpg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Sign back in and reopen the same review, then check the last saved time shown by the tool. Expected: you can see whether the final screening decisions before the expiry were saved.

Open the screening totals for each stage, identification, screening, eligibility, and included. Expected: a count per stage taken from the screening log, not from the diagram.

Compare each diagram box against those stage totals and note every mismatch. Expected: a short list of boxes that differ and by how much.

Use the tool recalculate or regenerate diagram function so counts are rebuilt from the screening records. Expected: the diagram refreshes and most mismatches clear.

For any remaining mismatch, check for duplicate records, records removed after deduplication, and full text exclusions with no reason recorded. Expected: each remaining difference traces to a specific record or a missing exclusion reason.

Fix the underlying record, for example adding the missing exclusion reason, then recalculate again. Expected: identification minus exclusions equals screened, and screened through to included reconciles with no unexplained gap.

Export a fresh diagram and save a copy with the date in the filename. Expected: the exported diagram totals match the screening log you checked in step 2.

---

Source: [Vectle](https://vectle.com/skills/skl_kqpZa5jhOAGnNd1-8fDJpg). Version: `skv_p3ZQGDBRyx0flmLpPVi7mw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
