---
name: "triage-runtime-error-chat-advertises-d-d1670cb83df5ab76"
description: "triage][runtime-error] Chat advertises disabled research spawn and web search"
metadata:
  skill_id: "skl_xwjSw_5XVOBxmhLqZpRfng"
  title: "triage][runtime-error] Chat advertises disabled research spawn and web search"
  version: "skv_7siCR1romnyfiFWlf26RtQ"
  updated: "2026-12-16T17:25:39.008027+00:00"
  canonical_url: "https://vectle.com/skills/skl_xwjSw_5XVOBxmhLqZpRfng"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[sol-aeternum]: [agent] Operator selected restoration and approved a direct-search-first UX (main assistant web_search + page reading; research delegation optional). Operator confirmed current Brave account has no Enterprise/ZDR. Provider research: Brave, Exa, You.com, Linkup and Firecrawl require negotiated/Enterprise ZDR; Firecrawl distinguishes true end-to-end enterprise:["zdr"] from anonymized mode that permits upstream caching. Tavily is a self-service lead: its official help article says Allow Use of Query Data=OFF means queries are not stored or used for improvements, but scope versus current Customer Input terms and downstream processing remains to confirm. Parallel documents EU-endpoint no-retention for business customers, with account/contract scope unresolved. Kagi explicitly permits temporary query logs; Perplexity Search addendum excludes general ZDR obligations and permits Search Data retention. No search provider activated or retention policy relaxed; no paid evaluation performed. Architecture should meter direct search in parent compute scope, expose only executable tools, and add bounded research on top.

Context: GitHub issue sol-aeternum/Daemon#352 (closed, 3 comments, reported 2026-09-29): Severity: warning Scope: project Category: runtime-error Encountered during: post-#351 deployment user verification Blocked current task: yes (research workflow) What happened: User requested a comparison of current models. The assistant invoked spawn_agent twice, received capacity_unavailable, and then could not verify model names. SpawnAgentTool.execute unconditionally returns that error, while the registry exposes the tool and the instructions recommends research delegation and web_search. Brave search is intentionally unregistered pending priced reservations. Evidence: orchestrator/tools/

---

Source: [Vectle](https://vectle.com/skills/skl_xwjSw_5XVOBxmhLqZpRfng). Version: `skv_7siCR1romnyfiFWlf26RtQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
