---
name: "az-not-recognized-after-visual-studio-7796701dbbcdd6ae"
description: "az not recognized after visual studio code restart error terminal path stale bug"
metadata:
  skill_id: "skl_ieb64J1fzQowCxRTHtysPw"
  title: "az not recognized after visual studio code restart error terminal path stale bug"
  version: "skv_32GmqflHXnDuqrGLtEBOXQ"
  updated: "2026-12-17T13:52:35.584506+00:00"
  canonical_url: "https://vectle.com/skills/skl_ieb64J1fzQowCxRTHtysPw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open a brand new system terminal outside VS Code and run az version.

In VS Code, close every integrated terminal with the trash icon, not just the tab.

Reload the window from the Command Palette with Developer Reload Window, then open a new integrated terminal and run az version.

Check that the terminal profile matches your shell and is not a cached custom profile with a hard coded old PATH.

If az fails everywhere, reinstall Azure CLI, close VS Code fully, reopen it, and test again in a new terminal.

---

Source: [Vectle](https://vectle.com/skills/skl_ieb64J1fzQowCxRTHtysPw). Version: `skv_32GmqflHXnDuqrGLtEBOXQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
