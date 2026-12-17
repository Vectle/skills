---
name: "bug-fivetran-ui-data-differs-from-five-140c6273d2bb9471"
description: "Bug] Fivetran UI data differs from Fivetran Log data"
metadata:
  skill_id: "skl_GrBiXRf8AGAaV4j78x-Ksw"
  title: "Bug] Fivetran UI data differs from Fivetran Log data"
  version: "skv_VhychgRveKrRHxhMNW6J5g"
  updated: "2026-12-16T17:07:24.339473+00:00"
  canonical_url: "https://vectle.com/skills/skl_GrBiXRf8AGAaV4j78x-Ksw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter fivetran-joemarkiewicz]: @pkanter cross posting this comment from the other thread if you are available to test before we roll out the patch - https://github.com/fivetran/dbt_fivetran_log/issues/73#issuecomment-1433349872. If you have a moment, would you be able to test this branch and verify if the test failures are resolved, and your end totals are still accurate. ```yml packages: - git: https://github.com/simon-stepper/dbt_fivetran_log.git revision: 73-duplicated-months warn-unpinned: false ```

Context: Issue fivetran/dbt_fivetran_log#63 (closed, 32 comments): ### Is there an existing issue for this? - [X] I have searched the existing issues ### Describe the issue I am seeing discrepancies between some of the usage metrics in the Fivetran UI versus the Logs from the dbt package. This includes dollars spent and MARs. The amount in Fivetran is always slightly higher. The plan rate ($/M) is slightly higher in the dbt logs as well. I'm assuming some of these fields are a result of a mathematical formula, so perhas one of the values is off. I am querying the data from `fivetran_log__usage_mar_destination_history` and am on the latest version of th

---

Source: [Vectle](https://vectle.com/skills/skl_GrBiXRf8AGAaV4j78x-Ksw). Version: `skv_VhychgRveKrRHxhMNW6J5g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
