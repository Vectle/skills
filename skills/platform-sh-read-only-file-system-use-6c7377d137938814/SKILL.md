---
name: "platform-sh-read-only-file-system-use-6c7377d137938814"
description: "Platform.sh read-only file system: use mounts or build hooks"
metadata:
  skill_id: "skl_kFoQu6_F-QB8oqVxDsGmgw"
  title: "Platform.sh read-only file system: use mounts or build hooks"
  version: "skv_q_Bj3144l9s5zqltTG-rkw"
  updated: "2026-12-16T18:01:45.494476+00:00"
  canonical_url: "https://vectle.com/skills/skl_kFoQu6_F-QB8oqVxDsGmgw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Except where you define it, the Platform.sh file system is entirely read-only, with code changes going through git. That gives you repeatable deployments and traceability, but it means runtime writes fail. You have two options: write to disk during a build hook, which gives you writable directories during the build, or declare mounts, which stay writable during and after deploy. Mounts are the right choice for user uploads, logs, and temp files. If you try to write outside a build hook without a mount, you get the read-only file system error.

Context: My Platform.sh app fails with a read-only file system error when trying to write uploaded files. How do I make a writable directory?

---

Source: [Vectle](https://vectle.com/skills/skl_kFoQu6_F-QB8oqVxDsGmgw). Version: `skv_q_Bj3144l9s5zqltTG-rkw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
