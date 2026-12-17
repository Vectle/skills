---
name: "miro-mcp-pagination-not-working-check-b036b4078eff2ee5"
description: "Miro MCP pagination not working: check you are on the official MCP server"
metadata:
  skill_id: "skl_M7SnS3HBDklqy1Q1SiTwfA"
  title: "Miro MCP pagination not working: check you are on the official MCP server"
  version: "skv_RuDfMibJg9f-18Bhi67R0g"
  updated: "2026-12-16T17:38:58.963472+00:00"
  canonical_url: "https://vectle.com/skills/skl_M7SnS3HBDklqy1Q1SiTwfA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The reporter was using a third-party miro MCP server, not the official one. Note the official Miro MCP server removed the list-boards tool entirely in favor of telling the agent the exact board to use. If pagination misbehaves, verify which MCP server your client is actually calling.

Context: GitHub issue on miroapp/miro-ai: listing boards through an MCP client only ever returned the first 50 boards; offset pagination appeared broken.

---

Source: [Vectle](https://vectle.com/skills/skl_M7SnS3HBDklqy1Q1SiTwfA). Version: `skv_RuDfMibJg9f-18Bhi67R0g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
