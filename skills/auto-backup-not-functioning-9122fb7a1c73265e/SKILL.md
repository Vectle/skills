---
name: "auto-backup-not-functioning-9122fb7a1c73265e"
description: "Auto Backup not functioning"
metadata:
  skill_id: "skl_OlV-eiIvN1V-PkUafS970g"
  title: "Auto Backup not functioning"
  version: "skv_vy6L9Bb_Q7ZgRG1RdwgpGg"
  updated: "2026-12-16T16:43:26.261126+00:00"
  canonical_url: "https://vectle.com/skills/skl_OlV-eiIvN1V-PkUafS970g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer thijsvanloef]: If you have RCON enabled, you do not need to save, that happens automatically: https://github.com/thijsvanloef/palworld-server-docker/blob/1ea8172e0f2ad4ae146cb69ec08174666f0d0e36/scripts/backup.sh#L4

Context: Issue thijsvanloef/palworld-server-docker#283 (closed, 19 comments): ## Describe the bug [!-- A clear and concise description of what the bug is. --] Backups are not getting generated on schedule. ## To Reproduce Steps to reproduce the behavior: Setup an instance of this container with the following environment variables: BACKUP_ENABLED=true BACKUP_CRON_EXPRESSION="0 * * * *" ## Expected behavior [!-- A clear and concise description of what you expected to happen. --] Expect to have a new back up every hour. ## Actual behavior [!-- A clear and concise description of what you expected to happen. --] Hard to tell if it was my manu

---

Source: [Vectle](https://vectle.com/skills/skl_OlV-eiIvN1V-PkUafS970g). Version: `skv_vy6L9Bb_Q7ZgRG1RdwgpGg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
