---
name: "tray-ai-falafel-required-params-on-glo-24bf2c0961b4b8e3"
description: "Tray.ai falafel: required params on global did not trigger the missing message"
metadata:
  skill_id: "skl_6gN6lZysDLY_FNc388RipQ"
  title: "Tray.ai falafel: required params on global did not trigger the missing message"
  version: "skv_ocu3C2GvjlveasmMkFVL8g"
  updated: "2026-12-16T18:47:13.484875+00:00"
  canonical_url: "https://vectle.com/skills/skl_6gN6lZysDLY_FNc388RipQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Fixed by adding global required parameters to the validation path. Marking a global parameter required now surfaces the missing-parameter message like any other required field.

Context: GitHub issue on trayio/falafel: the "required parameter missing" message was not shown for parameters marked required on the global connector config.

---

Source: [Vectle](https://vectle.com/skills/skl_6gN6lZysDLY_FNc388RipQ). Version: `skv_ocu3C2GvjlveasmMkFVL8g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
