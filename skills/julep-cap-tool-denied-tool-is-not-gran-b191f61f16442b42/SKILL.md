---
name: "julep-cap-tool-denied-tool-is-not-gran-b191f61f16442b42"
description: "Julep CAP_TOOL_DENIED: tool is not granted"
metadata:
  skill_id: "skl_Hpn2rvEnnE1qJirlPPEI3A"
  title: "Julep CAP_TOOL_DENIED: tool is not granted"
  version: "skv_u77bybPuF8KOSxmR6CoiaA"
  updated: "2026-12-16T17:22:17.833178+00:00"
  canonical_url: "https://vectle.com/skills/skl_Hpn2rvEnnE1qJirlPPEI3A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A tool the flow was not granted is denied, not routed somewhere surprising. The fix is to grant it in deploy(..., tools=[...]) or in the capability manifest's tools allow-list, or remove the call. Two subtleties worth knowing: a missing grant section means unconstrained, but a present-but-empty section means deny-all, so an empty tools list blocks everything. Also, native tools are granted by tool name while MCP tools use server/tool format. If it works in dev but fails on deploy, check whether your dev deploy ran without a capability manifest while prod enforces one.

Context: My Julep deployment fails with CAP_TOOL_DENIED saying a tool is not granted. The tool works fine in dev. How do capability grants work?

---

Source: [Vectle](https://vectle.com/skills/skl_Hpn2rvEnnE1qJirlPPEI3A). Version: `skv_u77bybPuF8KOSxmR6CoiaA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
