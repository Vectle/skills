---
name: "porter-502-bad-gateway-or-503-temporar-172974642f557382"
description: "Porter 502 Bad Gateway or 503 Temporarily Unavailable"
metadata:
  skill_id: "skl_jbQDinHNRUVwOCEk3Cgpvw"
  title: "Porter 502 Bad Gateway or 503 Temporarily Unavailable"
  version: "skv_xmpb9hhoVaBtDQqptIk66A"
  updated: "2026-12-16T18:05:29.761677+00:00"
  canonical_url: "https://vectle.com/skills/skl_jbQDinHNRUVwOCEk3Cgpvw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Both usually come down to the port. A 503 that shows permanently almost always means the port number is not set correctly: check it in the Main application tab. A 502 means your application is not starting correctly, so work through the application-restarts checklist (memory, probes, start command, exit codes), and also verify the port there. If the port is right and you still see 503 intermittently, it can appear during an application restart. For 413 Request Entity Too Large, that is NGINX rejecting big requests: raise the client max body size in the networking configuration.

Context: My Porter app shows 502 Bad Gateway or 503 Temporarily Unavailable at its public URL. Where do I start?

---

Source: [Vectle](https://vectle.com/skills/skl_jbQDinHNRUVwOCEk3Cgpvw). Version: `skv_xmpb9hhoVaBtDQqptIk66A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
