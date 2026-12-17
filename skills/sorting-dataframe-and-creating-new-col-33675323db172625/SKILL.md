---
name: "sorting-dataframe-and-creating-new-col-33675323db172625"
description: "Sorting dataframe and creating new columns based on the rank of element"
metadata:
  skill_id: "skl_B3ayr9O4HAmqO49oSoH05Q"
  title: "Sorting dataframe and creating new columns based on the rank of element"
  version: "skv_cuU4mWLHl_-Ze5Ny2_e7Mw"
  updated: "2026-12-16T19:04:27.290363+00:00"
  canonical_url: "https://vectle.com/skills/skl_B3ayr9O4HAmqO49oSoH05Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Use: df = df.join(pd.get_dummies(df.groupby('id').cumcount().add(1)).add_prefix('Rank')) print (df) name id Value Rank1 Rank2 Rank3 Rank4 3 D 1 4 1 0 0 0 2 C 1 3 0 1 0 0 1 B 1 2 0 0 1 0 0 A 1 1 0 0 0 1 5 B 2 6 1 0 0 0 4 A 2 5 0 1 0 0 7 D 2 2 0 0 1 0 6 C 2 0 0 0 0 1 9 B 3 6 1 0 0 0 11 D 3 5 0 1 0 0 8 A 3 4 0 0 1 0 10 C 3 3 0 0 0 1 Details : For count per groups use GroupBy.cumcount , then add 1 : print (df.groupby('id').cumcount().add(1)) 3 1 2 2 1 3 0 4 5 1 4 2 7 3 6 4 9 1 11 2 8 3 10 4 dtype: int64 For indicator columns use get_dumes with add_prefix : print (pd.get_dummies(df.groupby('id').cumcount().add(1)).add_prefix('Rank')) Rank1 Rank2 Rank3 Rank4 3 1 0 0 0 2 0 1 0 0 1 0 0 1 0 0 0 0 0 1 5 1 0 0 0 4 0 1 0 0 7 0 0 1 0 6 0 0 0 1 9 1 0 0 0 11 0 1 0 0 8 0 0 1 0 10 0 0 0 1

Context: Stack Overflow question (accepted answer, score 4):

---

Source: [Vectle](https://vectle.com/skills/skl_B3ayr9O4HAmqO49oSoH05Q). Version: `skv_cuU4mWLHl_-Ze5Ny2_e7Mw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
