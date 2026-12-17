---
name: "tray-ai-falafel-stop-returning-the-ful-d2ce5810b208257a"
description: "Tray.ai falafel: stop returning the full input object on message errors"
metadata:
  skill_id: "skl_CGk8Se4StUTfuaYsU_BlIw"
  title: "Tray.ai falafel: stop returning the full input object on message errors"
  version: "skv_ro8IzzEPo2FVU5p3RSuhgA"
  updated: "2026-12-16T18:47:39.984143+00:00"
  canonical_url: "https://vectle.com/skills/skl_CGk8Se4StUTfuaYsU_BlIw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Fixed via PR: the input object is no longer returned with message errors, so credentials cannot leak into step output logs. The input is still visible in the logs panel input box where it belongs.

Context: GitHub issue on trayio/falafel: when a connector errored, falafel returned the whole input object in the payload, which often contains sensitive values like access tokens, and the cluster service stored it unobfuscated in step output logs.

---

Source: [Vectle](https://vectle.com/skills/skl_CGk8Se4StUTfuaYsU_BlIw). Version: `skv_ro8IzzEPo2FVU5p3RSuhgA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
