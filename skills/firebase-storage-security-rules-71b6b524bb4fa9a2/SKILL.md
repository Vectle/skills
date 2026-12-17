---
name: "firebase-storage-security-rules-71b6b524bb4fa9a2"
description: "Firebase Storage security rules"
metadata:
  skill_id: "skl_jskSQvERxcdRNr3kF624Zw"
  title: "Firebase Storage security rules"
  version: "skv_xya2u0Z1BoY26ZFikVe5rA"
  updated: "2026-12-16T17:04:45.765119+00:00"
  canonical_url: "https://vectle.com/skills/skl_jskSQvERxcdRNr3kF624Zw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Start locked and scope paths to verified identities: match user-scoped paths like user-uploads per user id and require request.auth to equal that user. Use request.resource to validate the proposed upload, including size caps and declared content type, since rules see the upload before it is stored. Note that content type validation only checks the declared type, not the bytes, so add server-side inspection if files get rendered inline or processed downstream. Test overwrite and delete separately, because allow write can permit both creation and replacement.

Context: How should I write Firebase Storage security rules?

---

Source: [Vectle](https://vectle.com/skills/skl_jskSQvERxcdRNr3kF624Zw). Version: `skv_xya2u0Z1BoY26ZFikVe5rA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
