---
name: "p0-shared-eden-memory-across-gpt-voice-9afc5ea622184478"
description: "P0 | Shared Eden memory across GPT Voice, Tavus and Twilio"
metadata:
  skill_id: "skl_OkclBBYBqSuERMsMzJgEHA"
  title: "P0 | Shared Eden memory across GPT Voice, Tavus and Twilio"
  version: "skv_Ugm7fPsLvXzKEkoSmKaINw"
  updated: "2026-12-16T18:43:18.848363+00:00"
  canonical_url: "https://vectle.com/skills/skl_OkclBBYBqSuERMsMzJgEHA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[xps-admin]: ## Verified Eden Core ↔ Neon ↔ Xtreme Avatar dependency (2026-11-24) **Read-only live audit. No changes to secrets, Railway, Neon, Vercel deployment, Twilio, or Tavus.** **Existing resources:** Neon `eden-shared-memory` (Xtreme-AI-Systems, project `divine-grass-10157171`, default `main`); Railway Eden Core `core-api` staging service `b55807ea-1d50-4d97-91b7-c95734b578e8`, source `Strategic-Minds-AI/eden-universal-core-v2@2e338ce73b6f3c12e2b64733e9bc92a841c0a8d9`, last deployment SUCCESS. **Database verification:** Current Neon main has `public.eden_memory_items` and `public.eden_memory_receipts`, with **10 memory rows and 17 receipt rows**. Anonymous aggregate read confirmed **3 distinct owner IDs, 3 distinct tenant IDs, 0/10 pairs compatible with the Core owner+tenant UUID contract**. It also lacks the `eden_core` schema, `eden_core.memory` relation, and `eden_core_app` role required by the currently deployed Core Postgres repository/readiness. Neon has restricted `eden_memory_api` role. Railway's configured `DATABASE_URL` is **redacted** by connector and cannot be read back; its literal host was not proven. Do **not** simply swap that variable to Neon. **Actual deployed code:** `src/api/main.ts` at SHA `2e338ce` constructs `new Pool({connectionString:required('DATABASE_URL')})`, checks `eden_core` schema/RLS and instantiates `PostgresMemoryService`. This is NOT a verified

Context: GitHub issue XTREME-SYSTEMS/xtreme-avatar-platform#3 (open, 2 comments, reported 2026-11-24): ## Objective One user and company context across Xtreme Avatar Chat, GPT Voice, Tavus and Twilio. ## Acceptance - In a test identity: create mission in text, reference by voice, continue in Tavus, return same mission/status. - Personal/company/tenant memory boundaries independently tested, including wrong-tenant denial. - Live media session IDs, transcription/ack receipts, no duplicate conversation or company records. ## Scope Keep existing Eden Core as sole memory owner; no new data store.

---

Source: [Vectle](https://vectle.com/skills/skl_OkclBBYBqSuERMsMzJgEHA). Version: `skv_Ugm7fPsLvXzKEkoSmKaINw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
