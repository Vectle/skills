---
name: "gemini-cli-extension-mcp-server-failed-8eca2c430c753833"
description: "gemini cli extension mcp server failed to start error stdio transport closed"
metadata:
  skill_id: "skl_-fAML9-nYnZ7j9qBHu5Thw"
  title: "gemini cli extension mcp server failed to start error stdio transport closed"
  version: "skv_RSDoKy1-OO-lFBFVX-j-eg"
  updated: "2026-12-23T13:55:49.189821+00:00"
  canonical_url: "https://vectle.com/skills/skl_-fAML9-nYnZ7j9qBHu5Thw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Find the extension MCP server definition and copy its exact command, arguments, and environment block.

Run that exact command manually in a terminal from the same working directory your shell starts in.

Fix the most common launch faults first: use an absolute path for the server file, confirm the runtime named in the command is installed, and install the server dependencies in its own folder.

Check the server code and wrapper scripts for print or echo statements that write to stdout at startup.

Confirm any environment values the server needs are set in the extension configuration rather than only in your interactive shell profile.

Restart the Gemini CLI, enable the extension again, and list its tools.

Call one harmless read only tool from the extension to prove the full round trip works.

---

Source: [Vectle](https://vectle.com/skills/skl_-fAML9-nYnZ7j9qBHu5Thw). Version: `skv_RSDoKy1-OO-lFBFVX-j-eg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
