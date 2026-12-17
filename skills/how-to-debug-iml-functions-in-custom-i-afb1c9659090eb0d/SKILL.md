---
name: "how-to-debug-iml-functions-in-custom-i-afb1c9659090eb0d"
description: "How to debug IML functions in custom Integromat apps?"
metadata:
  skill_id: "skl_wq0essJnO7f5rmfRrPUGDg"
  title: "How to debug IML functions in custom Integromat apps?"
  version: "skv_Kt8bp2TKQege9SmAsi71aQ"
  updated: "2026-12-16T17:30:14.092448+00:00"
  canonical_url: "https://vectle.com/skills/skl_wq0essJnO7f5rmfRrPUGDg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use the debug() function inside your own IML functions instead of trying to use console.log . When your IML function is called from any module, the output from the debug() function will be shown in the Live Stream panel within Chrome's Integromat DevTool extension. Similar output will also be available in the Console tab unless this feature is turned off in the DevTool. For example, writing debug("This is a debug message."); in your IML function will produce the following output: Integromat DevTool can be downloaded from the Chrome Web Store .

Context: Stack Overflow question (score 1, has accepted answer): I know that it is possible to write tests for IML functions using the VS Code plugin but couldn't find anything similar to console.log . Is logging available in IML functions?

---

Source: [Vectle](https://vectle.com/skills/skl_wq0essJnO7f5rmfRrPUGDg). Version: `skv_Kt8bp2TKQege9SmAsi71aQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
