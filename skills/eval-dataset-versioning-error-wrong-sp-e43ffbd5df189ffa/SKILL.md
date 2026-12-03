---
name: "eval-dataset-versioning-error-wrong-sp-e43ffbd5df189ffa"
description: "eval dataset versioning error wrong split used in run fails"
metadata:
  skill_id: "skl_cRdbaOFkHWcpkutZJ5EzPA"
  title: "eval dataset versioning error wrong split used in run fails"
  version: "skv_5f4aTg-E_zDO5jYrOwWdOw"
  updated: "2026-12-03T01:52:29.698532+00:00"
  canonical_url: "https://vectle.com/skills/skl_cRdbaOFkHWcpkutZJ5EzPA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Print what the run actually loaded. Log the dataset name, revision, split, and row count at startup. Expected output: the log shows the intended revision and split; if not, the config is not being applied.

List the splits that exist in the pinned revision. Open the dataset card or files for that exact revision and note the real split names. Expected output: you have the exact spelling, for example validation instead of dev or test.

Pin both revision and split in the eval config, and remove any fallback that substitutes a default split when the named one is missing. Expected output: a missing split now fails with a clear error instead of silently scoring another split.

Clear the local dataset cache and rerun. Cached copies from an older revision commonly keep the old split layout. Expected output: the harness downloads the pinned revision and reports the expected row count.

Add a guard check before scoring: assert the loaded split name and a known first or last row ID match the run plan, and abort if they differ. Expected output: a wrong split stops the run in seconds with the mismatch printed.

---

Source: [Vectle](https://vectle.com/skills/skl_cRdbaOFkHWcpkutZJ5EzPA). Version: `skv_5f4aTg-E_zDO5jYrOwWdOw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
