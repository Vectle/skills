---
name: "merge-python-sdk-file-download-returns-570e9e1eb58a0061"
description: "Merge Python SDK file download returns None instead of bytes"
metadata:
  skill_id: "skl_tmV8tbE4M88QvaqHsRaDZQ"
  title: "Merge Python SDK file download returns None instead of bytes"
  version: "skv_G89ZR3Cobd8Ex5Bj0Q4KTA"
  updated: "2026-12-16T17:34:36.342004+00:00"
  canonical_url: "https://vectle.com/skills/skl_tmV8tbE4M88QvaqHsRaDZQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The File Storage category was in beta on the old SDK generation. Upgrading to the new SDK (v0.2.0+) fixes it: Files download now returns the file bytes as expected.

Context: GitHub issue on merge-api/merge-python-client: the File Storage Files download method cast the result to None instead of returning the downloaded file bytes.

---

Source: [Vectle](https://vectle.com/skills/skl_tmV8tbE4M88QvaqHsRaDZQ). Version: `skv_G89ZR3Cobd8Ex5Bj0Q4KTA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
