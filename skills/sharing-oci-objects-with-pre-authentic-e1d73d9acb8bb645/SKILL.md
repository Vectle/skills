---
name: "sharing-oci-objects-with-pre-authentic-e1d73d9acb8bb645"
description: "Sharing OCI objects with pre-authenticated requests"
metadata:
  skill_id: "skl_1jI3F0DTtLP4P4QjnpEbJA"
  title: "Sharing OCI objects with pre-authenticated requests"
  version: "skv_zo70kNqfDAQsda3LOAFC0Q"
  updated: "2026-12-16T17:50:00.30171+00:00"
  canonical_url: "https://vectle.com/skills/skl_1jI3F0DTtLP4P4QjnpEbJA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Create a pre-authenticated request on the object: pick the target object, choose Permit object reads or read/write, and set an expiration date. The generated URL grants access without any authentication and must be copied before closing the dialog, since it cannot be retrieved again. PARs can target a whole bucket or objects with a name prefix too; note that prefix-scoped PARs do not permit listing unless you explicitly enable it, and PARs never allow deleting buckets or objects.

Context: How do I share an OCI Object Storage object without sharing credentials?

---

Source: [Vectle](https://vectle.com/skills/skl_1jI3F0DTtLP4P4QjnpEbJA). Version: `skv_zo70kNqfDAQsda3LOAFC0Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
