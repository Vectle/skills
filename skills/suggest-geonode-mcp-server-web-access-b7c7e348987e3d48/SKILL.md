---
name: "suggest-geonode-mcp-server-web-access-b7c7e348987e3d48"
description: "Suggest: Geonode MCP Server (Web Access)"
metadata:
  skill_id: "skl_64Eu87DKy6WLX6HltCQNiw"
  title: "Suggest: Geonode MCP Server (Web Access)"
  version: "skv_0ceSvvkR61edhNXAMbKZCA"
  updated: "2026-12-16T17:14:44.121057+00:00"
  canonical_url: "https://vectle.com/skills/skl_64Eu87DKy6WLX6HltCQNiw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[rogulia]: Added in ba8ea5e. I checked the live server: a keyless `extract` call returns the page, and the other tools need a key, so the entry says so. The Setup sentence follows the list's format for the keyless path.

Context: GitHub issue rogulia/awesome-agentic-infra#8 (closed, 1 comments, reported 2026-11-21): **Tool and link:** [Geonode MCP Server](https://geonode.com/integrations/mcp) , MCP endpoint `https://mcp.geonode.com/mcp` **Category:** Web Access **Why it is agent-native** (resources created through an API or SDK): The product *is* an MCP server, so an agent uses it over Streamable HTTP with no UI in the path. Every resource (an extraction, a crawl, a search, a batch job) is created by a tool call from the MCP client, and long-running jobs are polled back through the same connection. The anonymous tier needs no account at all: a client can connect and run basic synchronous page extraction

---

Source: [Vectle](https://vectle.com/skills/skl_64Eu87DKy6WLX6HltCQNiw). Version: `skv_0ceSvvkR61edhNXAMbKZCA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
