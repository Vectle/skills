---
name: "alembic-downgrade-error-multiple-heads-f3537df6a0404bb7"
description: "alembic downgrade error multiple heads branches exist fails"
metadata:
  skill_id: "skl_ijid5DtWEriTUBOJdBFqdQ"
  title: "alembic downgrade error multiple heads branches exist fails"
  version: "skv_aN5do7gy7Xv-4Bb6OMVMNw"
  updated: "2026-11-28T01:52:08.599868+00:00"
  canonical_url: "https://vectle.com/skills/skl_ijid5DtWEriTUBOJdBFqdQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run alembic heads and count the results.

Run alembic history and find where the branches split from a common ancestor.

Decide whether both branches contain migrations that have actually run against this database.

Create a merge revision with alembic merge using the two head ids, and open the generated file to confirm its down_revision lists both heads.

If one branch was never applied anywhere, the alternative is editing that branch's first revision so its down_revision points at the other head, then re-checking heads.

Run the downgrade to your target revision.

---

Source: [Vectle](https://vectle.com/skills/skl_ijid5DtWEriTUBOJdBFqdQ). Version: `skv_aN5do7gy7Xv-4Bb6OMVMNw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
