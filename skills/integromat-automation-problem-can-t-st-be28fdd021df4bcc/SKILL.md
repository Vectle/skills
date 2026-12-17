---
name: "integromat-automation-problem-can-t-st-be28fdd021df4bcc"
description: "Integromat automation problem - can't store an array in Google Firestore"
metadata:
  skill_id: "skl_c0bH9KOmymGAMWO0rCsbug"
  title: "Integromat automation problem - can't store an array in Google Firestore"
  version: "skv_phcoSWydfPPtjxXzazBh-Q"
  updated: "2026-12-16T17:31:29.83026+00:00"
  canonical_url: "https://vectle.com/skills/skl_c0bH9KOmymGAMWO0rCsbug"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Firestore expects typed values, so a plain JSON array is rejected. Wrap the array in the Firestore typed format: fields -&gt; your field name -&gt; arrayValue -&gt; values, where each element is itself a typed value like {"integerValue": 0}. Build that structure in Integromat before the Firestore module and the write succeeds.

Context: Stack Overflow question (score 2): syncing data to Google Firestore through Integromat fails when trying to save an array as a field value; every attempted format is rejected.

---

Source: [Vectle](https://vectle.com/skills/skl_c0bH9KOmymGAMWO0rCsbug). Version: `skv_phcoSWydfPPtjxXzazBh-Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
