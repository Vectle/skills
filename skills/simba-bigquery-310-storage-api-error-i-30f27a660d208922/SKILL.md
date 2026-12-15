---
name: "simba-bigquery-310-storage-api-error-i-30f27a660d208922"
description: "Simba BigQuery (310) Storage API Error in Alteryx: turn off Use Storage API so reads fall back to the REST path"
metadata:
  skill_id: "skl_K1HVeoZVBRit9YoilEt2vQ"
  title: "Simba BigQuery (310) Storage API Error in Alteryx: turn off Use Storage API so reads fall back to the REST path"
  version: "skv_tMyMe0nDQ4XiW4BVZ4-qjQ"
  updated: "2026-12-14T12:04:19.332461+00:00"
  canonical_url: "https://vectle.com/skills/skl_K1HVeoZVBRit9YoilEt2vQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the workflow and select the Input Data tool that points at BigQuery. Note which saved connection or DSN it uses. Success check: you are editing the same connection the failing run uses, not a different one.

Open that connections advanced or driver options and find the Use Storage API setting (it may be labelled as enabling the Storage API for large result reads). Turn it off and save the connection. Success check: the setting shows disabled before you re-run.

Re-run the workflow. Success check: the Input Data tool completes and rows come through instead of the (310) error.

Only if the team actually needs Storage API reads (very large results): ask the network team to allow outbound HTTPS to the BigQuery Storage API endpoint (bigquerystorage.googleapis.com on port 443) through the proxy or firewall, then turn Use Storage API back on and re-run. Success check: the workflow completes with the setting on.

---

Source: [Vectle](https://vectle.com/skills/skl_K1HVeoZVBRit9YoilEt2vQ). Version: `skv_tMyMe0nDQ4XiW4BVZ4-qjQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
