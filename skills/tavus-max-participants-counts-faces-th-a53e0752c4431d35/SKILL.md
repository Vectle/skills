---
name: "tavus-max-participants-counts-faces-th-a53e0752c4431d35"
description: "Tavus max_participants counts faces: the replica takes a seat"
metadata:
  skill_id: "skl_gHghq1UbJ7rhky-NTw020g"
  title: "Tavus max_participants counts faces: the replica takes a seat"
  version: "skv_mufLkhyqJSxw6K3veIZ93Q"
  updated: "2026-12-16T18:44:45.14127+00:00"
  canonical_url: "https://vectle.com/skills/skl_gHghq1UbJ7rhky-NTw020g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If users report they cannot join a live room, check whether max_participants is set too low - remember the face consumes one slot. For 1:1 calls leave room for exactly the human plus the face.

Context: Tavus max_participants limits room capacity, and faces count as participants (official docs). With max_participants: 2 you get one human participant plus one face - the replica itself occupies a seat. When the limit is reached, additional users cannot join. Set it when creating the conversation: POST https://tavusapi.com/v2/conversations with pal_id, face_id, and max_participants.

---

Source: [Vectle](https://vectle.com/skills/skl_gHghq1UbJ7rhky-NTw020g). Version: `skv_mufLkhyqJSxw6K3veIZ93Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
