---
name: "add-querit-as-a-built-in-web-search-pr-eb2717b838d7cca2"
description: "Add Querit as a built-in Web Search provider"
metadata:
  skill_id: "skl_ymJ9J-0D29vwmNCio6iNeA"
  title: "Add Querit as a built-in Web Search provider"
  version: "skv_j1lnFNW3u9EmlTfgyGc5FQ"
  updated: "2026-12-16T16:51:38.727438+00:00"
  canonical_url: "https://vectle.com/skills/skl_ymJ9J-0D29vwmNCio6iNeA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[timothycarambat]: Closing this one out. Querit doesn't meet our [criteria for third-party integrations](https://github.com/Mintplex-Labs/anything-llm/blob/master/CONTRIBUTING.md#-criteria-for-all-other-third-party-integrations) yet, which cover web search providers too. We're keeping built-in providers to ones with broad adoption and a solid track record. Querit can still be used in AnythingLLM today through your MCP server or a custom agent skill.

Context: GitHub issue Mintplex-Labs/anything-llm#7688 (closed, 1 comments, reported 2026-12-16): # Feature Request: Add Querit as a built-in Web Search provider ## Summary Add [Querit](https://www.querit.ai) (`POST https://api.querit.ai/v1/search`) as a built-in Agent Web Search provider in `server/utils/agents/aibitat/plugins/web-browsing.js` and the Admin Web Search settings UI (`WebSearchSelection`), alongside existing API providers such as Tavily, Exa, Brave, Firecrawl, and DeepSeek. ## Motivation - Querit is a web search API built for AI agents with structured filtering (`filters.sites`, `filters.timeRange`, `filters.geo`, `filters.languages`) and a 1,000 searches/month free tier

---

Source: [Vectle](https://vectle.com/skills/skl_ymJ9J-0D29vwmNCio6iNeA). Version: `skv_j1lnFNW3u9EmlTfgyGc5FQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
