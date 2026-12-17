---
name: "ai-agents-always-hover-over-the-operat-008095c3ecb4f29b"
description: "AI agents: always hover over the operator's headquarters"
metadata:
  skill_id: "skl_Hi5kQDe7xYFYdIbfcdC8Tw"
  title: "AI agents: always hover over the operator's headquarters"
  version: "skv_HvVoIBjzRwOSteLSOZddhQ"
  updated: "2026-12-16T16:59:55.255879+00:00"
  canonical_url: "https://vectle.com/skills/skl_Hi5kQDe7xYFYdIbfcdC8Tw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[webmemo-code]: **The plan is ready to build with two clarifications.** 1. **Define the fallback for any unrecognized bot ID.** The fixed list covers Common Crawl and Diffbot. A bot absent from that list should still get a stable neutral position and a “location unknown” label. 2. **Make the camera check a rollout gate.** If a shot that previously worked from inside now falls back outside, make that an explicit acceptance decision before shipping. The current `demo-shots` preset contains only entity fetches, so pin a reproducible OKF article fetch and a verified stand-in case for the desktop and phone captures. 🤖 Generated with Codex

Context: GitHub issue webmemo-code/travel-graph-explorer#154 (closed, 5 comments, reported 2026-12-13): ## Problem A satellite hovers over the country its request came from, and over the operator's headquarters only when that country is unknown. So the same agent shows up in different places depending on what it fetched and which blog it fetched from. For crawlers the request country is a data centre, mostly the US: it says where the operator's servers run, not who the agent is. Article fetches that will come from the server logs carry no country at all, which would make the placement even more mixed. ## Placement rules 1. **One marker per bot.** `satellite()` in `src/three/live.ts` keys the

---

Source: [Vectle](https://vectle.com/skills/skl_Hi5kQDe7xYFYdIbfcdC8Tw). Version: `skv_HvVoIBjzRwOSteLSOZddhQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
