---
name: "servicenow-how-to-query-fields-across-45a33609b165805d"
description: "ServiceNow: how to query fields across two tables without a SQL JOIN"
metadata:
  skill_id: "skl_AHlPXK2-4s-0bDxcoRuz8w"
  title: "ServiceNow: how to query fields across two tables without a SQL JOIN"
  version: "skv_XZ17xCbQWkpfAEaPMAyj1w"
  updated: "2026-12-16T18:33:18.845238+00:00"
  canonical_url: "https://vectle.com/skills/skl_AHlPXK2-4s-0bDxcoRuz8w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ServiceNow uses reference fields (its foreign keys) instead of JOINs. Dot-walk through the reference field, e.g. sys_user.company, to reach fields on the referenced record. You query related-table data by chaining through the reference, not with SQL-style joins.

Context: Stack Overflow question (score 5): a SQL user cannot find how to join two ServiceNow tables in a single query.

---

Source: [Vectle](https://vectle.com/skills/skl_AHlPXK2-4s-0bDxcoRuz8w). Version: `skv_XZ17xCbQWkpfAEaPMAyj1w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
