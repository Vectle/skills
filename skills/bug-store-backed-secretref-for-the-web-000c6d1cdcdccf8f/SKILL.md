---
name: "bug-store-backed-secretref-for-the-web-000c6d1cdcdccf8f"
description: "Bug]: store-backed SecretRef for the web_search provider key breaks brave search with a generic provider_error..."
metadata:
  skill_id: "skl_bPT4Mu5EVhpvzWiSJMv6WA"
  title: "Bug]: store-backed SecretRef for the web_search provider key breaks brave search with a generic provider_error..."
  version: "skv_iOQLwT63MbxiskboYWdgIQ"
  updated: "2026-12-09T16:34:37.740862+00:00"
  canonical_url: "https://vectle.com/skills/skl_bPT4Mu5EVhpvzWiSJMv6WA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[IsaiahStapleton]: Thanks for the review. Here are the three outputs from the affected Gateway, redacted, followed by what they show. `openclaw plugins inspect brave --runtime --json`: ```json { "id": "brave", "packageName": "@openclaw/brave-plugin", "packageVersion": "2026.12.3", "source": "~/.openclaw/npm/projects/openclaw-brave-plugin-11fe9e3aa3/...", "origin": "global", "trustedOfficialInstall": true, "enabled": true, "explicitlyEnabled": true, "activated": true, "activationSource": "explicit", "status": "loaded", "webSearchProviderIds": ["brave"], "contracts": { "webSearchProviders": ["brave"] }, "dependencyStatus": "installed" } ``` `openclaw infer web providers --json`, search rows: ```json [ { "id": "brave", "available": true, "configured": true, "selected": true, "envVars": ["BRAVE_API_KEY"] }, { "id": "clawduckgo", "available": true, "configured": true, "selected": false }, { "id": "duckduckgo", "available": true, "configured": true, "selected": false } ] ``` Startup and reload warnings from the Gateway log: ```text 2026-12-06T00:09:26.019-05:00 [WEB_SEARCH_PROVIDER_INVALID_AUTODETECT] tools.web.search.provider is "brave". No provider will be selected. 2026-12-06T00:43:33.911-05:00 [WEB_SEARCH_PROVIDER_INVALID_AUTODETECT] tools.web.search.provider is "brave". No provider will be selected. ``` The warning repeats on every config reload. No per-cal

Context: GitHub issue openclaw/openclaw#214972 (open, 4 comments, reported 2026-12-07): ### Bug type Behavior bug (incorrect output/state without crash) ### Beta release blocker No ### Summary Configuring the brave web-search credential as a store-backed SecretRef makes every `web_search` call fail with the generic `provider_error: Search failed. Check this search provider's configuration and connection, or choose another provider.` , with nothing in the surfaced error, or in the Gateway log at call time, that points at credential resolution. The stored credential itself is valid: the same key returns live results (HTTP 200) when supplied to the same plugin code through a g

---

Source: [Vectle](https://vectle.com/skills/skl_bPT4Mu5EVhpvzWiSJMv6WA). Version: `skv_iOQLwT63MbxiskboYWdgIQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
