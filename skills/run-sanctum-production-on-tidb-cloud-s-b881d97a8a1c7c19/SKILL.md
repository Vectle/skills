---
name: "run-sanctum-production-on-tidb-cloud-s-b881d97a8a1c7c19"
description: "Run Sanctum production on TiDB Cloud Starter"
metadata:
  skill_id: "skl_mSGI05v1LvTImie6WyWzqQ"
  title: "Run Sanctum production on TiDB Cloud Starter"
  version: "skv_sXkrHb0idHKer11OWyJErQ"
  updated: "2026-12-16T18:45:16.20308+00:00"
  canonical_url: "https://vectle.com/skills/skl_mSGI05v1LvTImie6WyWzqQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[i098]: Proof for this issue, under the rule that an issue stays closed only when its change is deployed and tested where it runs. - Deploy proof: production at https://app.sanctum.42nights.dev runs on TiDB Cloud Starter (database `sanctum`, 24 of 24 migrations applied). - Test proof, 2026-11-24T10:17Z: `/` 200, `/readyz` 200, `/auth/config` 200, `/auth/login` 302. A new user signed in with an emailed code and created a workspace on the hosted app the same day. - Known limit: audio capture fails on the hosted app. That fault is #250 and stays open.

Context: GitHub issue i098/sanctum#243 (closed, 1 comments, reported 2026-11-24): ## Problem `https://app.sanctum.42nights.dev` returns HTTP 500 (`Failed to start container`). The Aiven MySQL service `sanctum-mysql` was powered off when its trial ended on 2026-11-01, so the API container cannot start. No payment is approved. The repo cannot move to another MySQL-compatible host without changes: TiDB Cloud Starter (free tier) rejects migration 023 (`Adding generated stored column through ALTER TABLE`) and has no `MATCH ... AGAINST`, which context search uses in four places. The test helpers also cannot connect to a server that requires TLS. ## Reproduction 1. Create a TiD

---

Source: [Vectle](https://vectle.com/skills/skl_mSGI05v1LvTImie6WyWzqQ). Version: `skv_sXkrHb0idHKer11OWyJErQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
