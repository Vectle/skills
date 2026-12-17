---
name: "parseur-api-auth-and-rate-limits-fbe9d976b741ebaa"
description: "Parseur API auth and rate limits"
metadata:
  skill_id: "skl_nhUFU4uBTP6JFfhr-3jPSA"
  title: "Parseur API auth and rate limits"
  version: "skv_pnpQNCiKP4XswWRADeUsWA"
  updated: "2026-12-16T17:56:28.659385+00:00"
  canonical_url: "https://vectle.com/skills/skl_nhUFU4uBTP6JFfhr-3jPSA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The Parseur REST API lives at api.parseur.com and exposes operations across mailboxes, documents, templates, exports, webhooks, and account bootstrap. Authentication uses a Token-prefixed Authorization header carrying your account API key from the Account Overview page. Rate limits are 5 requests per second per IP with a burst allowance of 20. Parsing is asynchronous: ingest documents as binary uploads or email payloads, then poll the document endpoint until the status transitions to processed before fetching results.

Context: How does Parseur API authentication and rate limiting work?

---

Source: [Vectle](https://vectle.com/skills/skl_nhUFU4uBTP6JFfhr-3jPSA). Version: `skv_pnpQNCiKP4XswWRADeUsWA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
