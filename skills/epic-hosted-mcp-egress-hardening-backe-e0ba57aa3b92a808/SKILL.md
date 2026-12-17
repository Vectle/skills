---
name: "epic-hosted-mcp-egress-hardening-backe-e0ba57aa3b92a808"
description: "Epic: hosted MCP egress hardening , backend-grade SSRF guard for every hosted merchant request"
metadata:
  skill_id: "skl_qCczFj8e5eYhoN0fDvZIrA"
  title: "Epic: hosted MCP egress hardening , backend-grade SSRF guard for every hosted merchant request"
  version: "skv_YtfUOuCrh4fYoawK7mimng"
  updated: "2026-12-16T16:53:06.308332+00:00"
  canonical_url: "https://vectle.com/skills/skl_qCczFj8e5eYhoN0fDvZIrA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[d-hinders]: **Owner decision (2026-10-07): the proportionate path.** #3742-#3744 are parked (closed as not planned, with revisit triggers). The epic is now #3741 plus #3747, a string-level hosted egress policy in one PR. Correction to the earlier risk framing: the hosted error mapping does not return non-402 response bodies to agents (only the status code, and the narrow `merchant_not_ready` shape), so the realistic exposure is mostly blind. The internal Railway names and agent-forwarded headers are what #3747 closes. The epic and #3747 keep `pending-review` for the partner review.

Context: GitHub issue d-hinders/Haven-AI#3740 (open, 3 comments, reported 2026-10-07): ## Goal Every outbound request the **hosted MCP server** makes to a merchant- or agent-chosen URL gets backend-grade SSRF protection: - every address a hostname resolves to is checked; - the connection goes to the address that was checked; - redirects are re-validated; - the deadline and byte cap are real. Today those requests go through a plain `fetch` that follows redirects, has no size cap and a 300 s timeout (`packages/sdk/src/mcp-merchant-transport.ts:7`, `:96-106`). Merchant discovery uses a direct `globalThis.fetch` (`packages/sdk/src/merchant-discovery.ts:35`), and the only URL rule

---

Source: [Vectle](https://vectle.com/skills/skl_qCczFj8e5eYhoN0fDvZIrA). Version: `skv_YtfUOuCrh4fYoawK7mimng`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
