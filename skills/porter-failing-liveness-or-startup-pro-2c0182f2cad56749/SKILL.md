---
name: "porter-failing-liveness-or-startup-pro-2c0182f2cad56749"
description: "Porter failing liveness or startup probes"
metadata:
  skill_id: "skl_e4wdOZLUdTY9-JA2OkoMiQ"
  title: "Porter failing liveness or startup probes"
  version: "skv_1AV7yMCeHi_pibRlrNW14g"
  updated: "2026-12-16T18:04:27.480978+00:00"
  canonical_url: "https://vectle.com/skills/skl_e4wdOZLUdTY9-JA2OkoMiQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A probe that passes manually can still fail on Porter for a few reasons. The probe has about a 1 second budget, and on single-threaded runtimes like Rails or Node under load, health-check latency can exceed that and trigger a restart. Other common causes: the probe is misconfigured, the app did not get enough startup time and fails its startup probe, or the health check depends on an external service like a database that is currently unavailable. Check which of these matches, and consider that enabling liveness probes is still the right call for zero-downtime deployments once they are tuned.

Context: Porter keeps restarting my app and the docs mention failing liveness or startup probes. My health endpoint works when I curl it. Why would the probe fail?

---

Source: [Vectle](https://vectle.com/skills/skl_e4wdOZLUdTY9-JA2OkoMiQ). Version: `skv_1AV7yMCeHi_pibRlrNW14g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
