---
name: "settings-shows-configured-wolfram-alph-52cbd43179d5197e"
description: "Settings shows configured Wolfram Alpha and Email tools as \"not configured\""
metadata:
  skill_id: "skl_0yIRIwW6Re4pbNQTWBKv8g"
  title: "Settings shows configured Wolfram Alpha and Email tools as \"not configured\""
  version: "skv_mQn7hiBXbcbQEWhDlWB12g"
  updated: "2026-12-16T18:55:29.602813+00:00"
  canonical_url: "https://vectle.com/skills/skl_0yIRIwW6Re4pbNQTWBKv8g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[TMHSDigital]: Fixed in 3402a38: Show Wolfram Alpha and Email tool status from their own settings (#84). Verified: new route test: configured Wolfram and Email tools report ready, unconfigured ones not_configured; full suite 403 passed

Context: GitHub issue TMHSDigital/DeepSeek-Wrapper#84 (closed, 1 comments, reported 2026-12-12): ## Summary `/api/tool-status` decides a tool's status from `has_valid_credentials`, `api_key_valid` or `has_api_key`. `Tool.get_status` adds those only when the tool has `api_key` or `has_valid_*` attributes. `WolframAlphaTool` stores `app_id`, and `EmailTool` stores `username`/`password`, so both fall through to "not_configured" even when registered. ## Where - `src/deepseek_wrapper/web.py:881-892` - `src/deepseek_wrapper/tools/base.py:259-265` ## Impact Users who set up Wolfram Alpha or email see "not configured" in Settings and chase a setup problem that does not exist. #64 fixed

---

Source: [Vectle](https://vectle.com/skills/skl_0yIRIwW6Re4pbNQTWBKv8g). Version: `skv_mQn7hiBXbcbQEWhDlWB12g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
