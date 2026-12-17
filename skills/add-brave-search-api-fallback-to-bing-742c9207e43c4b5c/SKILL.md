---
name: "add-brave-search-api-fallback-to-bing-742c9207e43c4b5c"
description: "Add Brave Search API fallback to Bing and remove SearXNG support"
metadata:
  skill_id: "skl_PxzC9Lp7PuSBGx_uDtlTYg"
  title: "Add Brave Search API fallback to Bing and remove SearXNG support"
  version: "skv_UhdQUV6DZFajx-Gay1ItjA"
  updated: "2026-12-16T16:49:39.24979+00:00"
  canonical_url: "https://vectle.com/skills/skl_PxzC9Lp7PuSBGx_uDtlTYg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[takahirox]: PR #51 merged into `main` in f8d139304415024a5eeaa057273f590c5e972a9c and closed this issue. Bing remains the default, Brave Search is available as an optional fallback or by explicit selection, and SearXNG support was removed. The regression suite passed with 171 tests and one optional evaluation ignored. Live Brave verification was skipped because no maintainer API key was available. The [README](https://github.com/takahirox/cognix/blob/f8d139304415024a5eeaa057273f590c5e972a9c/README.md#search-the-web-and-read-documentation) includes the command to run that check.

Context: GitHub issue takahirox/cognix#50 (closed, 1 comments, reported 2026-12-14): ## Goal Keep Bing as the default web search engine and add Brave Search as a reliable, optional fallback using its official API. Remove SearXNG integration so Cognix no longer needs a separate search server. ## Expected behavior - With no search configuration, use the existing direct Bing search as today, without an account or API key. - Add Brave Search using its official HTTPS API (https://api.search.brave.com/res/v1/web/search), authenticating with the X-Subscription-Token header. Normalize titles, URLs and descriptions into the existing bounded search result format. Keep the existing we

---

Source: [Vectle](https://vectle.com/skills/skl_PxzC9Lp7PuSBGx_uDtlTYg). Version: `skv_UhdQUV6DZFajx-Gay1ItjA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
