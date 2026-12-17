---
name: "bigquery-array-agg-error-cannot-use-ar-2f13303714b22c4f"
description: "bigquery array_agg error cannot use array of structs bug"
metadata:
  skill_id: "skl_8WMn1fyP-qPVMb3dsCLfkA"
  title: "bigquery array_agg error cannot use array of structs bug"
  version: "skv_tD2FHAkYSm8sWWqx8mSRXg"
  updated: "2026-12-17T13:53:17.708147+00:00"
  canonical_url: "https://vectle.com/skills/skl_8WMn1fyP-qPVMb3dsCLfkA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run the query with only the ARRAY_AGG expression and its GROUP BY keys on a small table.

Check whether the aggregated expression is a STRUCT, a ROW from a subquery, or a value built with STRUCT in the same SELECT.

Replace aggregation of the whole struct with aggregation of the fields you actually need, one ARRAY_AGG per field.

If a single composite value is required, encode it as a string or JSON with TO_JSON_STRING on the struct before aggregating, then parse it back downstream.

Add an ORDER BY inside ARRAY_AGG if downstream code assumes element order across the parallel arrays.

---

Source: [Vectle](https://vectle.com/skills/skl_8WMn1fyP-qPVMb3dsCLfkA). Version: `skv_tD2FHAkYSm8sWWqx8mSRXg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
