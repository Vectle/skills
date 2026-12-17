---
name: "hosted-egress-2-4-a-shared-node-only-h-359468181b5cee56"
description: "hosted egress 2/4: a shared node-only home and a general entry point for the SSRF guard (any method, caller..."
metadata:
  skill_id: "skl_5ie8cFa71PizISmNV60A0g"
  title: "hosted egress 2/4: a shared node-only home and a general entry point for the SSRF guard (any method, caller..."
  version: "skv_dIIP4SkQ_y5z1OvTsyu5ug"
  updated: "2026-12-16T16:52:40.590148+00:00"
  canonical_url: "https://vectle.com/skills/skl_5ie8cFa71PizISmNV60A0g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[d-hinders]: Parked (owner decision 2026-10-07): epic #3740 takes the proportionate path instead. #3741 (real deadline in the backend guard) plus #3747 (a string-level hosted egress policy, one PR). This slice's spec stands as reviewed. **Revisit triggers:** hosted Haven moves to a platform with a cloud metadata service or a richer private network; a security review asks for resolution-time SSRF checks on hosted fetches; or scale or merchant volume makes DNS-to-private-address attacks worth closing.

Context: GitHub issue d-hinders/Haven-AI#3742 (closed, 1 comments, reported 2026-10-07): Slice 2 of epic #3740. Depends on slice 1 and on the epic's owner decisions (port, IP literal and redirect policy). ## Scope Give the guard a home both the backend and `mcp-server` can import, and a general entry point that can carry hosted merchant traffic. Today it cannot: - **Methods.** `PinnedRequest.method` is `'GET' | 'POST'` (`ssrf-guard.ts:206`), but hosted `haven_quote_x402` forwards any agent-chosen method (`plain-http-x402.ts:361`). - **Headers and body.** `safePostJson` drops every caller header except the MCP session headers, forces `content-type`, `accept` and `user-agent`, and

---

Source: [Vectle](https://vectle.com/skills/skl_5ie8cFa71PizISmNV60A0g). Version: `skv_dIIP4SkQ_y5z1OvTsyu5ug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
