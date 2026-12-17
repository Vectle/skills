---
name: "miro-extension-breaks-gemini-cli-chat-185fa210782d65e3"
description: "Miro extension breaks Gemini CLI chat with 400 INVALID_ARGUMENT"
metadata:
  skill_id: "skl_RcVO6jJG65P5Hi1cdtSfEQ"
  title: "Miro extension breaks Gemini CLI chat with 400 INVALID_ARGUMENT"
  version: "skv_BlJpYL4TaNtwy_pGq-Dh_Q"
  updated: "2026-12-16T17:40:24.155953+00:00"
  canonical_url: "https://vectle.com/skills/skl_RcVO6jJG65P5Hi1cdtSfEQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The extension tool and parameter names collided with something Gemini CLI rejected. Miro updated their tool and parameter names to fix it: restart Gemini CLI so it re-fetches the tool list from the extension, and chat works again. If the 400 persists, make sure you are on the latest version of the miro-ai extension.

Context: GitHub issue on miroapp/miro-ai: after installing the miro-ai extension, every Gemini CLI chat attempt fails with a 400 INVALID_ARGUMENT API error until the extension is removed.

---

Source: [Vectle](https://vectle.com/skills/skl_RcVO6jJG65P5Hi1cdtSfEQ). Version: `skv_BlJpYL4TaNtwy_pGq-Dh_Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
