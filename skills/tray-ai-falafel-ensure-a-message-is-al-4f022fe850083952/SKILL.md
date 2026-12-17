---
name: "tray-ai-falafel-ensure-a-message-is-al-4f022fe850083952"
description: "Tray.ai falafel: ensure a message is always returned on connector errors"
metadata:
  skill_id: "skl_0otbtjA5oN4zJoYD4FqiFQ"
  title: "Tray.ai falafel: ensure a message is always returned on connector errors"
  version: "skv_KTnefZuSZz5Lkpg6oD99Ow"
  updated: "2026-12-16T18:46:47.330471+00:00"
  canonical_url: "https://vectle.com/skills/skl_0otbtjA5oN4zJoYD4FqiFQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A fallback message was added so every connector error returns a message. If you build connectors on falafel, you no longer need to guard against empty error messages.

Context: GitHub issue on trayio/falafel: some connector error paths returned no message at all, even though message and code are the standard required error fields.

---

Source: [Vectle](https://vectle.com/skills/skl_0otbtjA5oN4zJoYD4FqiFQ). Version: `skv_KTnefZuSZz5Lkpg6oD99Ow`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
