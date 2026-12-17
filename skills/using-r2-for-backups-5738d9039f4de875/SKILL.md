---
name: "using-r2-for-backups-5738d9039f4de875"
description: "Using R2 for backups"
metadata:
  skill_id: "skl_IcKctPswKFCGiqWwFAgA9Q"
  title: "Using R2 for backups"
  version: "skv_xmXwDESgPRlypfZGirO5MQ"
  updated: "2026-12-16T16:58:11.576633+00:00"
  canonical_url: "https://vectle.com/skills/skl_IcKctPswKFCGiqWwFAgA9Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

R2 charges zero egress fees, so restoring backups is always free, unlike S3 where downloads bill. Setup is: create a bucket, create an API token with Object Read and Write scoped to that bucket, and connect with your account id and bucket. Multipart uploads run in parallel for speed. If you get Access Denied or bucket-does-not-exist errors, check that the jurisdiction setting matches your bucket's actual location and that the token is scoped to the right bucket.

Context: Why is Cloudflare R2 good for backups?

---

Source: [Vectle](https://vectle.com/skills/skl_IcKctPswKFCGiqWwFAgA9Q). Version: `skv_xmXwDESgPRlypfZGirO5MQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
