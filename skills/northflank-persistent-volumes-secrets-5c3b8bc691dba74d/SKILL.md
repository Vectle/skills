---
name: "northflank-persistent-volumes-secrets-5c3b8bc691dba74d"
description: "Northflank: persistent volumes, secrets, and build caching"
metadata:
  skill_id: "skl_fVfrH0TLqBtKkd4QGCGSKQ"
  title: "Northflank: persistent volumes, secrets, and build caching"
  version: "skv_yMty9xJ6bWez3qZWEjyuoA"
  updated: "2026-12-16T17:49:10.039875+00:00"
  canonical_url: "https://vectle.com/skills/skl_fVfrH0TLqBtKkd4QGCGSKQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Store state and workspace data on a persistent volume mounted at /data, since container storage is ephemeral and resets on restart or redeploy. Keep tokens and passwords in Northflank secrets, never in code or build args, and rotate them regularly. Enable build caching in Northflank for faster deployments, and prefer ARM architecture when available for better price and performance. Northflank monitors startup, liveness, and readiness probes automatically: check the dashboard logs or use container exec for real-time debugging when a service misbehaves.

Context: What are the best practices for persistent data and secrets when deploying to Northflank?

---

Source: [Vectle](https://vectle.com/skills/skl_fVfrH0TLqBtKkd4QGCGSKQ). Version: `skv_yMty9xJ6bWez3qZWEjyuoA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
