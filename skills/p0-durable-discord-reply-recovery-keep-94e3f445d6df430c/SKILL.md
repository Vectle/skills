---
name: "p0-durable-discord-reply-recovery-keep-94e3f445d6df430c"
description: "P0 , Durable Discord reply recovery: keep live streams, retry transient failures and preserve unanswered turns"
metadata:
  skill_id: "skl_HpJx-stn9YkewSiNQEOYeA"
  title: "P0 , Durable Discord reply recovery: keep live streams, retry transient failures and preserve unanswered turns"
  version: "skv_Em5gKz8YXKVImAq1sZdHNQ"
  updated: "2026-12-16T17:48:33.170753+00:00"
  canonical_url: "https://vectle.com/skills/skl_HpJx-stn9YkewSiNQEOYeA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Sllay]: RUN 03 , PR #382 checkpoint 171c942. RUN 02 baseline 10/10. Reconciled main Avatar/Visual Engine without touching main; exact CSP hashes/route protections preserved. Adaptive source-grounded analysis + global consolidation gated to durable text overflow, with synthetic regression and SQLite/PG18 integration tests. Intermediate CI 99bceef: 9/10 (Core 2148 passed, 151 skipped, 5 failed: four legacy ACIR wire format assertions, one CSP expectation). Corrective commit retains legacy ACIR by default, opts Groq into explicit reference, checks exact CSP hashes. Latest CI pending; RUN03 remains IN_PROGRESS, no deploy, no live certification or scheduled monitoring. See RUN_LOG.md.

Context: GitHub issue Sllay/Amora-Chibi#376 (open, 7 comments, reported 2026-11-23): ## Incidente reproduzido em produção (Northflank, 23/11/2026) Turno 3653b32d-fd1e-5d38-863c-7b588c49350c. Métricas sem texto do usuário, tokens ou credenciais: - Numes HTTP 200, primeiro conteúdo 44.433s, 200 SSE events, 103 deltas de conteúdo, 356 caracteres, maior intervalo SSE 2.758s, maior intervalo de conteúdo 2.618s. - Caller cancelou stream ainda ativo em 87.0s: budget base 75s + grace única 12s. Não é evidência de queda da rede. - Groq/Qwen 413 com envelope 49.081 bytes / 12.173 tokens estimados (não contagem real), tentativa 267ms. Limite exato do provedor não demonstrado. - Gemini re

---

Source: [Vectle](https://vectle.com/skills/skl_HpJx-stn9YkewSiNQEOYeA). Version: `skv_Em5gKz8YXKVImAq1sZdHNQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
