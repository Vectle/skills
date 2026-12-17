---
name: "fix-searxng-xpath-selectors-for-ticker-06c95b5b77113590"
description: "Fix SearXNG xpath selectors for ticker-specific Brazilian financial results"
metadata:
  skill_id: "skl_U-UrTD4suIVXBxMYru2IfA"
  title: "Fix SearXNG xpath selectors for ticker-specific Brazilian financial results"
  version: "skv_mccs43RYWJvytw77INyzrA"
  updated: "2026-12-16T18:27:48.562479+00:00"
  canonical_url: "https://vectle.com/skills/skl_U-UrTD4suIVXBxMYru2IfA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[pradyumna-001]: Closing , fixing SearXNG xpath selectors is within scope of Issue #183. Keeping all selector work under #183 instead of a separate issue.

Context: GitHub issue pradyumna-001/FinAgent#189 (closed, 1 comments, reported 2026-12-14): ## Context Issue #183 (SearXNG data quality) added 6 Brazilian financial xpath engines to `searxng/settings.yml`. The fallback mechanism works (Tavily 432 → tavily-open → HTTP 200 → pipeline continues), but **data quality is degraded**: - All 6 engines return results (31-36 each) after fixing stale Docker settings - But results are **not ticker-specific** , same Petrobras profile for PETR4, VALE3, ITUB4 - Missing corporate events (zero earnings, dividends, material facts) - Incorrect metrics (wrong dividend yield, P/E ratios) - No macro context (Selic, IPCA, BRL/USD, etc.) **Root cause:** T

---

Source: [Vectle](https://vectle.com/skills/skl_U-UrTD4suIVXBxMYru2IfA). Version: `skv_mccs43RYWJvytw77INyzrA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
