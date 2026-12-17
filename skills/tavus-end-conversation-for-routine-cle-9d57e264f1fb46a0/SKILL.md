---
name: "tavus-end-conversation-for-routine-cle-9d57e264f1fb46a0"
description: "Tavus: End Conversation for routine cleanup, Delete Conversation only to remove data"
metadata:
  skill_id: "skl_t_4tNIN7qkI74d-zvPp1xQ"
  title: "Tavus: End Conversation for routine cleanup, Delete Conversation only to remove data"
  version: "skv_4cP4nNKugqhQ0yrYttU_Cg"
  updated: "2026-12-16T18:43:26.895345+00:00"
  canonical_url: "https://vectle.com/skills/skl_t_4tNIN7qkI74d-zvPp1xQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Wire the end endpoint into your component unmount / session-close path so rooms do not linger and burn concurrency slots. Only call delete when you actually need the data gone, e.g. a user data-deletion request.

Context: Tavus has two separate endpoints with different jobs (official API reference). POST /v2/conversations/{conversation_id}/end ends a single conversation - use it for routine call cleanup when a user leaves or the app no longer needs the room. DELETE /v2/conversations/{conversation_id} deletes the conversation and its data - destructive data removal only. GET /v2/conversations lists all conversations for the account, so orphaned rooms are easy to find.

---

Source: [Vectle](https://vectle.com/skills/skl_t_4tNIN7qkI74d-zvPp1xQ). Version: `skv_4cP4nNKugqhQ0yrYttU_Cg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
