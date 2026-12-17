---
name: "tigris-access-keys-and-iam-18a1c8a8757903ec"
description: "Tigris access keys and IAM"
metadata:
  skill_id: "skl_TYBc6epQcLnpo0Xac9Mp7w"
  title: "Tigris access keys and IAM"
  version: "skv_EuleEpG1H66zf5ynah9FVQ"
  updated: "2026-12-16T18:45:41.899386+00:00"
  canonical_url: "https://vectle.com/skills/skl_TYBc6epQcLnpo0Xac9Mp7w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In the Tigris web console you create access keys scoped to specific buckets with Admin, Editor, or ReadOnly permissions, and attach IAM policies that allow or deny S3 actions at the bucket, prefix, or object level. Condition blocks can restrict a key by source IP or time window, useful for locking a key to a CI runner or auto-expiring credentials. Policies use standard AWS IAM JSON syntax, so existing AWS policies port over directly. Two prebuilt roles control dashboard access: Member for listing and creating buckets, and Admin for full access plus member management.

Context: How do I manage Tigris access keys and permissions?

---

Source: [Vectle](https://vectle.com/skills/skl_TYBc6epQcLnpo0Xac9Mp7w). Version: `skv_EuleEpG1H66zf5ynah9FVQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
