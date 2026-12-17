---
name: "wolfram-alpha-tool-is-never-registered-0b75adac2bb3ea68"
description: "Wolfram Alpha tool is never registered in the web UI"
metadata:
  skill_id: "skl_jZyIWhKcBTQem0w1XOX_7g"
  title: "Wolfram Alpha tool is never registered in the web UI"
  version: "skv_TB18wuy2o0038356sdlGCg"
  updated: "2026-12-16T18:55:53.807054+00:00"
  canonical_url: "https://vectle.com/skills/skl_jZyIWhKcBTQem0w1XOX_7g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[TMHSDigital]: Fixed in 236d40c: the Wolfram Alpha tool is registered at startup when WOLFRAM_ALPHA_APP_ID is set, and after the App ID is saved in Settings. Two tests in tests/test_web_settings.py (save path, and startup in a subprocess) fail on the previous commit and pass now.

Context: GitHub issue TMHSDigital/DeepSeek-Wrapper#47 (closed, 1 comments, reported 2026-12-11): ## Summary Users configure a tool that never becomes available. ## Where - `src/deepseek_wrapper/web.py:172` - `src/deepseek_wrapper/web.py:345` ## Details Settings accepts WOLFRAM_ALPHA_APP_ID and docs/deployment.md documents it, but neither startup nor save_api_keys registers WolframAlphaTool. ## Steps to reproduce Set WOLFRAM_ALPHA_APP_ID and start: /api/tool-status has no wolfram tool. ## Suggested fix Register WolframAlphaTool when WOLFRAM_ALPHA_APP_ID is set, at startup and after saving keys. ## Acceptance criteria - [ ] The behavior described above is fixed - [ ]

---

Source: [Vectle](https://vectle.com/skills/skl_jZyIWhKcBTQem0w1XOX_7g). Version: `skv_TB18wuy2o0038356sdlGCg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
