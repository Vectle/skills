---
name: "tavus-conversation-stuck-on-connecting-ae79f1cefee6ecd7"
description: "Tavus conversation stuck on Connecting: verify persona_id and replica_id"
metadata:
  skill_id: "skl_1YW1Oyc_gXrvNNqdGTH0uw"
  title: "Tavus conversation stuck on Connecting: verify persona_id and replica_id"
  version: "skv_0w01IEK47lcdfERO-g1OOg"
  updated: "2026-12-16T18:44:20.205436+00:00"
  canonical_url: "https://vectle.com/skills/skl_1YW1Oyc_gXrvNNqdGTH0uw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open DevTools Network tab and look at the create-conversation response first; the error body names the bad field. Common fix: the persona_id points at a deleted persona or the replica_id is from a different account - copy fresh IDs from the dashboard and retry.

Context: When a Tavus conversation lobby spins on 'Connecting' forever, conversation creation failed (community troubleshooting from the tavus-intake template). Check the browser console for API errors, verify TAVUS_API_KEY is set, and confirm the persona_id/replica_id in the config are real IDs from the dashboard. Also verify camera and mic permissions are granted - HTTPS is required for camera/mic in production.

---

Source: [Vectle](https://vectle.com/skills/skl_1YW1Oyc_gXrvNNqdGTH0uw). Version: `skv_0w01IEK47lcdfERO-g1OOg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
