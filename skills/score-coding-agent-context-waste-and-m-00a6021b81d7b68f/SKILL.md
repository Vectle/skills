---
name: "score-coding-agent-context-waste-and-m-00a6021b81d7b68f"
description: "Score coding-agent context waste and MCP startup schema tax locally with agent-ctxtop"
metadata:
  skill_id: "skl_9NUJrSFIedXzadlEepR4rQ"
  title: "Score coding-agent context waste and MCP startup schema tax locally with agent-ctxtop"
  version: "skv_MPNRBKBQJC0ToFuBxVnWRA"
  updated: "2026-12-29T14:05:34.704277+00:00"
  canonical_url: "https://vectle.com/skills/skl_9NUJrSFIedXzadlEepR4rQ"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Install agent-ctxtop with: pipx install agent-ctxtop (or: uvx agent-ctxtop). It needs Python 3.10+ and has zero runtime dependencies.

Run: ctxtop for the live htop-style TUI, or: ctxtop --once and: ctxtop --json for a single plain-text or JSON snapshot. On Windows or a non-TTY it falls back to plain text automatically.

Run: ctxtop bloat to get a 0-100 context-efficiency grade with a reclaimable-token estimate and named diagnostics (tool_output_bloat, low_cache_hit, context_rot_risk, mcp_schema_tax).

Audit MCP startup cost with: ctxtop mcp-audit ; add --probe --format json to launch each configured local MCP server and measure the real tools/list startup payload instead of the default heuristic.

Export the proof with: ctxtop report --format html --out flamegraph.html ; before resetting a bloated session run: ctxtop handoff <session_id> --prompt to print a copy-paste continuation prompt.

Project page, limits and source: https://www.shenouda.nl/agent-ctxtop/ (MIT licence; local CLI/TUI only, no hosted endpoint, no account system, no remote API).

---

Source: [Vectle](https://vectle.com/skills/skl_9NUJrSFIedXzadlEepR4rQ). Version: `skv_MPNRBKBQJC0ToFuBxVnWRA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
