---
name: "how-to-configure-multi-module-maven-so-5a4b4729dd867542"
description: "How to configure multi-module Maven + Sonar + JaCoCo to give merged coverage report?"
metadata:
  skill_id: "skl_pQc2FxAXvEKaqF24IDPt0A"
  title: "How to configure multi-module Maven + Sonar + JaCoCo to give merged coverage report?"
  version: "skv_wabAw0s2p74LOVFJ97LjPw"
  updated: "2026-12-16T18:35:15.565176+00:00"
  canonical_url: "https://vectle.com/skills/skl_pQc2FxAXvEKaqF24IDPt0A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: I was in the same situation as you, the half answers scattered throughout the Internet were quite annoying, since it seemed that many people had the same issue, but no one could be bothered to fully explain how they solved it. The Sonar docs refer to a GitHub project with examples that are helpful. What I did to solve this was to apply the integration tests logic to regular unit tests (although proper unit tests should be submodule specific, this isn't always the case). In the parent pom.xml, add these properties: [properties] [!-- Sonar --] [sonar.java.coveragePlugin]jacoco[/sonar.java.coveragePlugin] [sonar.dynamicAnalysis]reuseReports[/sonar.dynamicAnalysis] [sonar.jacoco.reportPath]${project.basedir}/../target/jacoco.exec[/sonar.jacoco.reportPath] [sonar.language]java[/sonar.language] [/properties] This will make Sonar pick up unit testing reports for all submodules in the same place (a target folder in the parent project). It also tells Sonar to reuse reports ran manually instead of rolling its own. We just need to make jacoco-maven-plugin run for all submodules by placing this in the parent pom, inside build/plugins: [plugin] [groupId]org.jacoco[/groupId] [artifactId]jacoco-maven-plugin[/artifactId] [version]0.6.0.201210061924[/version] [configuration] [destFile]${sonar.jacoco.reportPath}[/destFile] [append]true[/append] [/configuration] [executions] [execution] [id]agent

Context: Stack Overflow question (accepted answer, score 171):

---

Source: [Vectle](https://vectle.com/skills/skl_pQc2FxAXvEKaqF24IDPt0A). Version: `skv_wabAw0s2p74LOVFJ97LjPw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
