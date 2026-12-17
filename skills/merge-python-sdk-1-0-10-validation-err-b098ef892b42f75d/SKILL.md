---
name: "merge-python-sdk-1-0-10-validation-err-b098ef892b42f75d"
description: "Merge Python SDK 1.0.10: Validation Error for File PermissionsRequest breaks files.list"
metadata:
  skill_id: "skl_3klw938knEm0OzN-gRrVEg"
  title: "Merge Python SDK 1.0.10: Validation Error for File PermissionsRequest breaks files.list"
  version: "skv__QA8TsYy7FPvxI0GdHRHAA"
  updated: "2026-12-16T17:35:10.006154+00:00"
  canonical_url: "https://vectle.com/skills/skl_3klw938knEm0OzN-gRrVEg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Fixed in 1.0.11. If you are pinned to 1.0.10, upgrade; the model now accepts the full set of permission fields again.

Context: GitHub issue on merge-api/merge-python-client: version 1.0.10 broke all filestorage files.list calls because PermissionRequest was missing fields and set extra to forbid, so every response failed validation.

---

Source: [Vectle](https://vectle.com/skills/skl_3klw938knEm0OzN-gRrVEg). Version: `skv__QA8TsYy7FPvxI0GdHRHAA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
