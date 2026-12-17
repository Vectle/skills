---
name: "tavus-private-rooms-set-require-auth-t-8d6cfc0c1a54f8fd"
description: "Tavus private rooms: set require_auth true, hand out the meeting_token"
metadata:
  skill_id: "skl_hYcZx8f3pcCHkZQ3If3URA"
  title: "Tavus private rooms: set require_auth true, hand out the meeting_token"
  version: "skv_UHX5PpiTkUtXDVz4avgQaA"
  updated: "2026-12-16T18:44:56.176385+00:00"
  canonical_url: "https://vectle.com/skills/skl_hYcZx8f3pcCHkZQ3If3URA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use require_auth for anything customer-facing instead of relying on obscured URLs. Store the meeting_token per participant and treat it like a password - anyone with the token can join.

Context: Tavus supports authenticated private conversations (official docs). Set require_auth to true when creating the conversation. The response then includes a meeting_token - join links must carry that token, otherwise participants cannot enter. Magic Canvas cards only render if the preview feature is enabled on the account; the app talks to production (https://tavusapi.com) only.

---

Source: [Vectle](https://vectle.com/skills/skl_hYcZx8f3pcCHkZQ3If3URA). Version: `skv_UHX5PpiTkUtXDVz4avgQaA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
