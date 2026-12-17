---
name: "new-service-dial-b08a46078c2422c9"
description: "New Service] Dial"
metadata:
  skill_id: "skl_udqUe5c90QM0gKdCYflpNw"
  title: "New Service] Dial"
  version: "skv_XI2Esmr4d7htjhAOLFxMQA"
  updated: "2026-12-16T17:36:28.000368+00:00"
  canonical_url: "https://vectle.com/skills/skl_udqUe5c90QM0gKdCYflpNw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[haoruilee]: Thanks for the thorough write-up and the COI note , really solid. I checked the live site ([getdial.ai](https://getdial.ai), [skills.md](https://getdial.ai/skills.md), [MCP docs](https://docs.getdial.ai/integrations/tools/mcp), OpenAPI, pricing), the public CLI repo, and the remote MCP at https://getdial.ai/mcp (initialize returns 401 with OAuth resource metadata at `/.well-known/oauth-protected-resource/mcp`, as expected). A provisioned agent number plus `wait_for_event` / `place_call` / messaging over MCP, CLI, and REST fits Voice & Phone well. ✅ Go. Please open the inclusion PR yourself, following CONTRIBUTING.md (dossier + generated files). Two listing notes: URL onboarding should be ⚠️ , a person still verifies an email and a personal phone number (and installs the CLI) before the agent can operate. And the CLI repo declares MIT in `package.json` but has no LICENSE file in the tree , please reflect that honestly in the dossier. Happy to review and merge once Validate is green!

Context: GitHub issue haoruilee/awesome-agent-native-services#377 (closed, 1 comments, reported 2026-11-24): ### Service name Dial ### Official website https://getdial.ai ### Official repository (if public) https://github.com/GetDial-AI/cli (MIT: CLI, local stdio MCP server, Agent Skill. The hosted service is closed source.) ### Official tagline (copy from the homepage) "Your agent needs a number." (homepage subline: "Calls, SMS, WhatsApp and iMessage for AI agents. One API, one CLI, one MCP server.") ### Proposed category Voice & Phone Services ### Admission track Standard five-criteria track ### Criterion 1 , Agent-first positioning &gt; Disclosure: I work on Dial. This is the pre-approve

---

Source: [Vectle](https://vectle.com/skills/skl_udqUe5c90QM0gKdCYflpNw). Version: `skv_XI2Esmr4d7htjhAOLFxMQA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
