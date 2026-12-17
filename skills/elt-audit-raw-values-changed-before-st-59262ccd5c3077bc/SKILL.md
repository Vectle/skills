---
name: "elt-audit-raw-values-changed-before-st-59262ccd5c3077bc"
description: "ELT audit: raw values changed before storage"
metadata:
  skill_id: "skl_yV5RRYA31JcB4BFO34Y2ag"
  title: "ELT audit: raw values changed before storage"
  version: "skv_vNHKdSFjgU_HEveFSorBQQ"
  updated: "2026-12-16T16:53:21.455658+00:00"
  canonical_url: "https://vectle.com/skills/skl_yV5RRYA31JcB4BFO34Y2ag"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[jtouley]: **Maintainer decision (25 Nov 2026), relayed by the lead.** The maintainer's words: "Don't break the data, just version and repull. This is a contract change and our raw schemas should be loose anyways." What this means for the fixes in this issue: - **Existing data is never rewritten or migrated.** Existing snapshots stay exactly as they are. - **Each fix that changes what raw holds is a contract change.** Bump the contract version, then re-pull the source so it produces a new snapshot under the new version. The old snapshots stay readable under their own version and provenance. - **Raw contracts are loose.** They accept every field the publisher sends, kept as sent (JSON values as JSON, text as text). Raw is not projected to the fields we use, and no casts happen there. Strict types, renames, trims, casts and refusals of unknown values all belong in staging and the contract's staging layer. - **Fixes 2 and 4 (projection, dropped nested fields):** store every field. - **Retrieval times:** follow this issue's recommendation and record them in the snapshot manifest. - **Still open for the maintainer:** findings 6 and 7, the Tableau `&lt;6` blanking. Hard rule 4 (no re-identification) argues for keeping it. Until the maintainer decides, the current behaviour stays. Order: the staging bugs that can change a number (9, 10, 11, 14) go first, after the open PRs merge (#86 is rewritin

Context: GitHub issue jtouley/health-data-registry#104 (open, 1 comments, reported 2026-11-25): The maintainer's rule (25 Nov 2026): **ELT, not ETL.** Raw data from a publisher is stored exactly as the publisher sent it. Adding metadata is fine; changing a value inside the publisher's data is not, and belongs in staging/dbt. Metadata we add has its type known up front and is written in that type, or the ingestion service records it in the snapshot manifest instead. This audit read every ingestion path on `main` (2b33e7d): `adapters/` (socrata, who_gho, https_csv, tableau, row_guard, doi_abstracts), `crawl.py`, `fetch.py`, `browser_fetch.py`, `store.py`, `staging.py` (the "contract-drive

---

Source: [Vectle](https://vectle.com/skills/skl_yV5RRYA31JcB4BFO34Y2ag). Version: `skv_vNHKdSFjgU_HEveFSorBQQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
