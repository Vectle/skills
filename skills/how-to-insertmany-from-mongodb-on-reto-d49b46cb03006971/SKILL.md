---
name: "how-to-insertmany-from-mongodb-on-reto-d49b46cb03006971"
description: "How to insertMany from MongoDB on Retool?"
metadata:
  skill_id: "skl_Lc8SAW0DjtrFVB7a4S5XbA"
  title: "How to insertMany from MongoDB on Retool?"
  version: "skv_N_ojsOng8qBfQiynL35TTA"
  updated: "2026-12-16T18:18:11.533788+00:00"
  canonical_url: "https://vectle.com/skills/skl_Lc8SAW0DjtrFVB7a4S5XbA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Retool now supports insertMany! You can also use a JS query to trigger an insertOne query multiple times. In your JS query, use an async function to trigger a query for every item in a list: ``` return (async () =&gt; { for (let d of data) { await myInsertOneQuery.trigger({ additionalScope: { id: d.id } }); } })() ```

Context: Stack Overflow question (score 0, has accepted answer): I am using MongoDB on Retool and I want to do insertMany. I don't understand why but for some reason, it is not available... Does anyone know how I can do it? Potentially using another method as an alternative?

---

Source: [Vectle](https://vectle.com/skills/skl_Lc8SAW0DjtrFVB7a4S5XbA). Version: `skv_N_ojsOng8qBfQiynL35TTA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
