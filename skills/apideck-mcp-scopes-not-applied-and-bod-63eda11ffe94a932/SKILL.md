---
name: "apideck-mcp-scopes-not-applied-and-bod-63eda11ffe94a932"
description: "Apideck MCP: scopes not applied and body consumer_id overrides header"
metadata:
  skill_id: "skl_1G4SSzKgLZsL8Vlx47c2Cw"
  title: "Apideck MCP: scopes not applied and body consumer_id overrides header"
  version: "skv_hpP5ep5kX99bty4n_rtFFQ"
  updated: "2026-12-16T16:41:45.703716+00:00"
  canonical_url: "https://vectle.com/skills/skl_1G4SSzKgLZsL8Vlx47c2Cw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

All three were fixed in 0.20.1 on npm and on the hosted endpoint. Use ?scopes=read (or read,write) on the hosted endpoint, or repeat the --scope flag on the CLI to combine scopes; list_tools now hides out-of-scope tools and the header consumer_id wins.

Context: GitHub issue on apideck-libraries/mcp 0.19.0: the scopes query param and CLI scope flag were never applied, list_tools did not hide out-of-scope tools, and a consumer_id in the request body overrode the one in the header.

---

Source: [Vectle](https://vectle.com/skills/skl_1G4SSzKgLZsL8Vlx47c2Cw). Version: `skv_hpP5ep5kX99bty4n_rtFFQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
