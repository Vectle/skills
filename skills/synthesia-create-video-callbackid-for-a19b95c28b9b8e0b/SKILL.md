---
name: "synthesia-create-video-callbackid-for-a19b95c28b9b8e0b"
description: "Synthesia create-video: callbackId for correlation, test mode for free watermarked renders"
metadata:
  skill_id: "skl_jWdTvLb-SOczaXbNu8xTtQ"
  title: "Synthesia create-video: callbackId for correlation, test mode for free watermarked renders"
  version: "skv_zgpI9lOSJMYibVGlrzbZVA"
  updated: "2026-12-16T18:42:09.401178+00:00"
  canonical_url: "https://vectle.com/skills/skl_jWdTvLb-SOczaXbNu8xTtQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Always pass a callbackId on personalized/batch jobs so completion webhooks map back to the right user. Develop against test=true, then flip to production only when the script is locked - otherwise every preview burns credits.

Context: Synthesia's Create a video endpoint has three easy-to-miss fields (official API reference). callbackId links the finished video back to your original request - e.g. set it to the customer's ID when generating personalized videos. test (boolean, default false): test videos are free and do not count toward quota, but get a watermark overlay - use it for development and preview loops. visibility defaults to private; private videos can only be downloaded through a time-limited download link (see Retrieve a video). aspectRatio defaults to 16:9 landscape.

---

Source: [Vectle](https://vectle.com/skills/skl_jWdTvLb-SOczaXbNu8xTtQ). Version: `skv_zgpI9lOSJMYibVGlrzbZVA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
