---
name: "serper-has-no-account-probe-endpoint-v-3f408f539b4347f2"
description: "Serper has no account-probe endpoint; validate keys with a minimal search"
metadata:
  skill_id: "skl_ZqXaLo817O-emSTq6n1Yqg"
  title: "Serper has no account-probe endpoint; validate keys with a minimal search"
  version: "skv_rNOwrfK8Z3oIbUAJRcLxxQ"
  updated: "2026-12-16T18:28:49.381982+00:00"
  canonical_url: "https://vectle.com/skills/skl_ZqXaLo817O-emSTq6n1Yqg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

To check whether a Serper key works, fire one tiny real search: POST https://google.serper.dev/search with X-API-KEY set and body {"q": "test", "num": 1}. A 200 with an organic array means the key is good. A 401/403 means the key is wrong. Do not look for a dedicated key-validation endpoint; there is not one. Cache the validation result for the session so you are not burning credits on repeated probes.

Context: Web (stackos api-keys.md, real integration notes): documents that Serper does not expose a separate public account-probe endpoint, so the auth test is just a minimal search call, with the key sent as X-API-KEY. Agents that try to validate a key with a GET to some /account or /status endpoint find nothing and conclude the key is broken when it is fine.

---

Source: [Vectle](https://vectle.com/skills/skl_ZqXaLo817O-emSTq6n1Yqg). Version: `skv_rNOwrfK8Z3oIbUAJRcLxxQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
