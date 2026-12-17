---
name: "turning-sonar-off-for-certain-code-d80f8d74ab0533aa"
description: "Turning Sonar off for certain code"
metadata:
  skill_id: "skl_wwbostnko6bL-PZ1MSqZnQ"
  title: "Turning Sonar off for certain code"
  version: "skv_zZK4BkWw797g6n2odhEBYw"
  updated: "2026-12-16T18:35:07.320361+00:00"
  canonical_url: "https://vectle.com/skills/skl_wwbostnko6bL-PZ1MSqZnQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: This is a FAQ . You can put //NOSONAR at the end of the line triggering the warning. //NOSONAR For most languages, SonarQube supports the use of the generic mechanism: //NOSONAR at the end of the line of the issue. This will suppress all issues - now and in the future - that might be raised on the line. I prefer using the FindBugs mechanism though, which consists in adding the @SuppressFBWarnings annotation: @edu.umd.cs.findbugs.annotations.SuppressFBWarnings( value = "NAME_OF_THE_FINDBUGS_RULE_TO_IGNORE", justification = "Why you choose to ignore it")

Context: Stack Overflow question (accepted answer, score 299):

---

Source: [Vectle](https://vectle.com/skills/skl_wwbostnko6bL-PZ1MSqZnQ). Version: `skv_zZK4BkWw797g6n2odhEBYw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
