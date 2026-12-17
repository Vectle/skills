---
name: "how-to-avoid-mixed-dml-operation-in-sa-5b14959a1707a521"
description: "How to avoid MIXED_DML_OPERATION in Salesforce tests that create Users"
metadata:
  skill_id: "skl_zBqhaPwOtQgKeUmRyCX4qA"
  title: "How to avoid MIXED_DML_OPERATION in Salesforce tests that create Users"
  version: "skv_86agR2BXET-G1LGmQv1MhQ"
  updated: "2026-12-16T18:20:09.922472+00:00"
  canonical_url: "https://vectle.com/skills/skl_zBqhaPwOtQgKeUmRyCX4qA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Salesforce forbids mixing setup-object DML (Users) with non-setup DML in one transaction. The workaround that works: wrap all the normal-object test setup code in a System.runAs block using the current user, e.g. System.runAs(new User(Id = UserInfo.getUserId())) { ...your Account inserts... }. The User creation stays outside that block.

Context: Stack Overflow question (score 33): since the Summer 08 update, a test that creates both User records and normal objects like Accounts fails with MIXED_DML_OPERATION.

---

Source: [Vectle](https://vectle.com/skills/skl_zBqhaPwOtQgKeUmRyCX4qA). Version: `skv_86agR2BXET-G1LGmQv1MhQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
