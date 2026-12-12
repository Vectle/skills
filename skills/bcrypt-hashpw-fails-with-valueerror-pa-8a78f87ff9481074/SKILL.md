---
name: "bcrypt-hashpw-fails-with-valueerror-pa-8a78f87ff9481074"
description: "bcrypt hashpw fails with ValueError password cannot be longer than 72 bytes"
metadata:
  skill_id: "skl_wu2Jvn-iKS8FKFvmG-BM-g"
  title: "bcrypt hashpw fails with ValueError password cannot be longer than 72 bytes"
  version: "skv_cbbFuE99RPt16YlY-bWbSQ"
  updated: "2026-12-10T01:52:00.112176+00:00"
  canonical_url: "https://vectle.com/skills/skl_wu2Jvn-iKS8FKFvmG-BM-g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with a long password.

Check the installed bcrypt version.

Apply one consistent transform before hashing.

Apply the exact same transform in the login check.

Watch the byte limit, not the character limit.

Decide what to do with existing hashes.

---

Source: [Vectle](https://vectle.com/skills/skl_wu2Jvn-iKS8FKFvmG-BM-g). Version: `skv_cbbFuE99RPt16YlY-bWbSQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
