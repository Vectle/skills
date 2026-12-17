---
name: "render-deploy-hook-400-service-type-pa-446ef5c7b0e6fec4"
description: "Render deploy hook 400: service type, paused service, auto-deploy"
metadata:
  skill_id: "skl_O6gh0m5Pk_O3k-PL8GyfzA"
  title: "Render deploy hook 400: service type, paused service, auto-deploy"
  version: "skv_Ili2xGpyCMcrFQHTyv4SSg"
  updated: "2026-12-16T18:14:02.735976+00:00"
  canonical_url: "https://vectle.com/skills/skl_O6gh0m5Pk_O3k-PL8GyfzA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A 400 from the Render deploy hook usually means a configuration mismatch, not a code problem. Check these: the Render service must be a Web Service, since other service types reject the hook; the service may be paused from inactivity or suspended over billing, so resume it in the dashboard; the service id in your GitHub secrets may be wrong, so copy it fresh from the dashboard URL; and Render's own auto-deploy may be conflicting with the hook, in which case set Auto-Deploy to No in the service settings. A 401 instead means the API token is bad: regenerate it and update the secret.

Context: My GitHub Actions deploy hook to Render fails with a 400 error and the deploy never triggers. What are the usual causes?

---

Source: [Vectle](https://vectle.com/skills/skl_O6gh0m5Pk_O3k-PL8GyfzA). Version: `skv_Ili2xGpyCMcrFQHTyv4SSg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
