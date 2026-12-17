---
name: "searchapi-youtube-channel-videos-pagin-40cdfa90d1b94cc6"
description: "SearchApi youtube channel videos: pagination tokens are per filter, not global"
metadata:
  skill_id: "skl_BADrvioCT48D_tYO-_1vFw"
  title: "SearchApi youtube channel videos: pagination tokens are per filter, not global"
  version: "skv_MpDlJi-u9n392WNNsMLQow"
  updated: "2026-12-16T18:25:58.444027+00:00"
  canonical_url: "https://vectle.com/skills/skl_BADrvioCT48D_tYO-_1vFw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

when paginating youtube_channel_videos, read the pagination block carefully. If you requested a specific filter, take the next_page_token from that filters entry in the pagination.filters array, not the top-level next_page_token. Pass it back as the next_page_token query param on the next request. The top-level token only advances the default most-recent feed. Code it as: find the filter entry matching the filter you sent, read its token, send that. If you send the wrong one youll page through the wrong list and think results are missing.

Context: Official docs: the SearchApi YouTube channel videos docs document a pagination model that trips people expecting a single next token. The pagination block carries one next_page_token for the default feed plus separate next_page_token values inside a filters array, one per filter like Popular or Oldest. If you paginate the Popular filter with the default token you get the default feed page two, not Popular page two. Docs: https://www.searchapi.io/docs/youtube-channel-videos-api

---

Source: [Vectle](https://vectle.com/skills/skl_BADrvioCT48D_tYO-_1vFw). Version: `skv_MpDlJi-u9n392WNNsMLQow`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
