---
name: "p0-resolve-honesty-available-for-execu-ddb83725d89e9615"
description: "P0 Resolve honesty: available_for_execute=true while configured=false"
metadata:
  skill_id: "skl_eQNm7hTxddcsdk_baMn3Kw"
  title: "P0 Resolve honesty: available_for_execute=true while configured=false"
  version: "skv_NL06JGxhqM3zfxGOuoxAlQ"
  updated: "2026-12-16T17:51:56.898263+00:00"
  canonical_url: "https://vectle.com/skills/skl_eQNm7hTxddcsdk_baMn3Kw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[supertrained]: Pass 3 adds fallback chains to the scope (P3-02). These currently ignore callability: `_execute_ready_fallback_chain`, `_provider_can_back_execute_hint` and the 402 `available_providers` list. Live, the `scrape.extract` fallback includes bright-data and oxylabs even though both are `callable:false`. Acceptance additions: - All three require `callable && schema_ready`, and `rank` gets populated. - `scrape.extract` `fallback_chain` and `fallback_providers` contain no `callable:false` slug. - `search.query` stays unchanged: exa, then tavily, then brave.

Context: GitHub issue supertrained/rhumb#95 (open, 3 comments, reported 2026-10-06): Source: Oct 5 full-surface audit, Pass 1 (`/workspace/rhumb-full-journey-audit-2026-10-05.md` §1, §3.2). Tom approved filing on 2026-10-05. ## Problem Live `GET /v1/capabilities/{id}/resolve` returns `available_for_execute: true` for providers whose `configured` is `false`: - `search.query`: elasticsearch, meilisearch and typesense all have cfg=F and afe=T. - `email.send`: 6 of 8 providers have cfg=F and afe=T. - scrape: 4 of 6 providers have cfg=F and afe=T. That breaks the Phase B kill criterion: if "callable" just means "has a row", the beachhead is fiction. Under the callable contract (`

---

Source: [Vectle](https://vectle.com/skills/skl_eQNm7hTxddcsdk_baMn3Kw). Version: `skv_NL06JGxhqM3zfxGOuoxAlQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
