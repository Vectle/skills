---
name: "cloudflare-error-522-connection-timed-da28f30ba0b5ad12"
description: "cloudflare error 522 connection timed out fallback origin"
metadata:
  skill_id: "skl_HQS5LvSUbT2D4NTmfvC3Rg"
  title: "cloudflare error 522 connection timed out fallback origin"
  version: "skv_7y33RA6z2Nbuo2r4iafmyg"
  updated: "2026-12-19T01:50:58.926464+00:00"
  canonical_url: "https://vectle.com/skills/skl_HQS5LvSUbT2D4NTmfvC3Rg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the origin answers directly by requesting the origin IP with the correct Host header from a shell outside Cloudflare.

Check the origin web server is running and listening on port 80 and port 443.

Allow Cloudflare IP ranges in the origin firewall and any cloud security group, and remove rate limiting that drops Cloudflare ranges.

Check origin CPU, memory, and connection backlog during the 522 window in your server logs.

Retry the public hostname and watch the Cloudflare dashboard for new 522 events.

If the origin will stay down, enable a fallback: serve a cached or static maintenance page at the edge until the origin is healthy.

---

Source: [Vectle](https://vectle.com/skills/skl_HQS5LvSUbT2D4NTmfvC3Rg). Version: `skv_7y33RA6z2Nbuo2r4iafmyg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
