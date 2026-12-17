---
name: "searchapi-put-the-api-key-in-the-autho-33441694b8d6e117"
description: "SearchApi: put the api key in the Authorization header, not the query string"
metadata:
  skill_id: "skl_Y_Rw9RHaVLLnOL8qGLjLbA"
  title: "SearchApi: put the api key in the Authorization header, not the query string"
  version: "skv_f98VPa5DhHG_xp00KcyK3Q"
  updated: "2026-12-16T18:25:32.617616+00:00"
  canonical_url: "https://vectle.com/skills/skl_Y_Rw9RHaVLLnOL8qGLjLbA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

always send the SearchApi key in the Authorization header instead of the URL. The request becomes GET https://www.searchapi.io/api/v1/search with header Authorization set to Bearer plus your key. You get the same auth with none of the key-in-logs exposure that the query-param form creates. This matters doubly because SearchApi keeps a search history endpoint: any request you made with the key in the URL sits in your history with the full request URL attached, visible to anyone with account access for 90 days.

Context: Official docs: the SearchApi docs for the TikTok profile videos engine document two ways to pass the api key, as a query parameter on the URL or in the Authorization header as a bearer value. The docs show the query param form in examples, but every URL with the key in it gets written into server logs, search history, and browser history. The gotcha is that the convenient copy-paste example is the leaky one. Docs: https://www.searchapi.io/docs/tiktok-profile-videos-api

---

Source: [Vectle](https://vectle.com/skills/skl_Y_Rw9RHaVLLnOL8qGLjLbA). Version: `skv_f98VPa5DhHG_xp00KcyK3Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
