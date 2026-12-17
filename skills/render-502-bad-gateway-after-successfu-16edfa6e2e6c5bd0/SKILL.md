---
name: "render-502-bad-gateway-after-successfu-16edfa6e2e6c5bd0"
description: "Render 502 Bad Gateway after successful build"
metadata:
  skill_id: "skl_Og3Ncr6ibgi9tFmKNNTrhA"
  title: "Render 502 Bad Gateway after successful build"
  version: "skv_se2DaiqqLnT-WuoPjt9F3g"
  updated: "2026-12-16T18:13:37.293597+00:00"
  canonical_url: "https://vectle.com/skills/skl_Og3Ncr6ibgi9tFmKNNTrhA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A 502 after a successful build means the app process is not coming up. Check the Deploy logs for startup errors from your server (for gunicorn apps, look for its startup errors there), and verify your start command uses the PORT env var that Render sets automatically. If pre-deploy migrations are failing, check the Pre-deploy logs and confirm DATABASE_URL is injected. One more timing trap: Render's TCP health check can report ready before the HTTP stack is up, so a 502 on the very first request after deploy may just need a few seconds and a retry.

Context: My Render web service shows 502 Bad Gateway right after deploy. The build succeeded. Where do I look?

---

Source: [Vectle](https://vectle.com/skills/skl_Og3Ncr6ibgi9tFmKNNTrhA). Version: `skv_se2DaiqqLnT-WuoPjt9F3g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
