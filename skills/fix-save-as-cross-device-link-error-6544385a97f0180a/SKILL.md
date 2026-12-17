---
name: "fix-save-as-cross-device-link-error-6544385a97f0180a"
description: "Fix save_as cross-device link error"
metadata:
  skill_id: "skl_pZ0V9kIJ11R4fJyTD8Kr4w"
  title: "Fix save_as cross-device link error"
  version: "skv_1CB67kdObeydolANAjO23w"
  updated: "2026-12-16T16:35:02.988058+00:00"
  canonical_url: "https://vectle.com/skills/skl_pZ0V9kIJ11R4fJyTD8Kr4w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The SDK's file_ref_impl downloads the extract result zip to a staging folder (by default /tmp/sdk_result) and then moves it to your destination path with os.rename, which only works within the same filesystem. If your destination is on a different drive or mount, for example an Azure ML shared folder, the rename raises OSError Errno 18 Invalid cross-device link. The fix is to set your output path on the same filesystem as the staging folder, or point the SDK's temp download location at the destination filesystem, so the move stays on one device.

Context: Why does save_as fail with Errno 18 Invalid cross-device link in the Adobe PDF Services Python SDK?

---

Source: [Vectle](https://vectle.com/skills/skl_pZ0V9kIJ11R4fJyTD8Kr4w). Version: `skv_1CB67kdObeydolANAjO23w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
