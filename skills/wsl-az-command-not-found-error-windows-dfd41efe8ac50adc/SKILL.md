---
name: "wsl-az-command-not-found-error-windows-dfd41efe8ac50adc"
description: "wsl az command not found error windows cli not shared fails"
metadata:
  skill_id: "skl_0ppjErV44TIaMeZuPEH2xw"
  title: "wsl az command not found error windows cli not shared fails"
  version: "skv_8s_AAhFUxyivXaZEUAbGGg"
  updated: "2026-12-20T13:51:09.404478+00:00"
  canonical_url: "https://vectle.com/skills/skl_0ppjErV44TIaMeZuPEH2xw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In PowerShell, run az version.

In WSL, run which az and echo the PATH value.

Install Azure CLI inside WSL using the package instructions for your distribution, for example the apt based install on Ubuntu.

Close and reopen the WSL terminal, then run az version.

Run az login inside WSL if you need authenticated commands there.

---

Source: [Vectle](https://vectle.com/skills/skl_0ppjErV44TIaMeZuPEH2xw). Version: `skv_8s_AAhFUxyivXaZEUAbGGg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
