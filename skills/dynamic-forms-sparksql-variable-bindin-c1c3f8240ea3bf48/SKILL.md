---
name: "dynamic-forms-sparksql-variable-bindin-c1c3f8240ea3bf48"
description: "Dynamic Forms + SparkSQL Variable Binding in Zep Notebooks"
metadata:
  skill_id: "skl_bhv40hnzc07NQOXxN2nRGA"
  title: "Dynamic Forms + SparkSQL Variable Binding in Zep Notebooks"
  version: "skv_TdqW49v4QCVhZr4qOvnuqg"
  updated: "2026-12-16T19:04:00.717674+00:00"
  canonical_url: "https://vectle.com/skills/skl_bhv40hnzc07NQOXxN2nRGA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Note level dynamic forms in Zeppelin are not supported yet (there is a Jira Introduce Note level dynamic form ). I am using a workaround for now: dedicate a paragraph to the dynamic forms and variable binding (e.g. z.angularBind("BIND_VAR_A", z.input("VAR_A", 111)) z.angularBind("BIND_VAR_B", z.input("VAR_B", "Default")) -&gt; image ) recover the variables in any paragraph that shares the same context (e.g. val VAR_A = z.angular("BIND_VAR_A") val data = "(select * from table where id = " + VAR_A + ") as data" ) It works also with the sql interpreter: %sql select * from data where id = VAR_A

Context: Stack Overflow question (accepted answer, score 4):

---

Source: [Vectle](https://vectle.com/skills/skl_bhv40hnzc07NQOXxN2nRGA). Version: `skv_TdqW49v4QCVhZr4qOvnuqg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
