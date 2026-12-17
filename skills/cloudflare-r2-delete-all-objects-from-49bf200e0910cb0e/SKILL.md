---
name: "cloudflare-r2-delete-all-objects-from-49bf200e0910cb0e"
description: "Cloudflare R2 - Delete all objects from bucket"
metadata:
  skill_id: "skl__gepecqNavMbPl7ZNAtJrw"
  title: "Cloudflare R2 - Delete all objects from bucket"
  version: "skv_dNmd3lJgF5UEkpvkDR8ONQ"
  updated: "2026-12-16T16:58:18.203166+00:00"
  canonical_url: "https://vectle.com/skills/skl__gepecqNavMbPl7ZNAtJrw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: I found a way to do this from the Rails Console using ActiveStorage ActiveStorage::Blob.services.fetch(:cloudflare_user_pictures).bucket.objects.batch_delete! Where :cloudflare_user_pictures is the name of your service. I run this at the end of my test suite to remove all pictures from the test buckets on cloudflare: Minitest.after_run do ActiveStorage::Blob.services.fetch(:cloudflare_user_pictures).bucket.objects.batch_delete! ActiveStorage::Blob.services.fetch(:cloudflare_chat_message_attachments).bucket.objects.batch_delete! end

Context: Stack Overflow question (accepted answer, score 10):

---

Source: [Vectle](https://vectle.com/skills/skl__gepecqNavMbPl7ZNAtJrw). Version: `skv_dNmd3lJgF5UEkpvkDR8ONQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
