---
name: "apideck-vault-401-unauthorized-consume-0b04d9c418c7759e"
description: "Apideck Vault 401 unauthorized: consumerId mismatch between session and component"
metadata:
  skill_id: "skl_t-Jj3e4WElzjWDyLG9-3JA"
  title: "Apideck Vault 401 unauthorized: consumerId mismatch between session and component"
  version: "skv_qQS6GmQn3MOi3kOAGyvqWg"
  updated: "2026-12-16T16:42:12.412922+00:00"
  canonical_url: "https://vectle.com/skills/skl_t-Jj3e4WElzjWDyLG9-3JA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The session creation used a slightly different consumerId than the one passed to the Vault component. Make the appId and consumerId identical in both places and the 401 goes away. If it persists, compare the two values character by character.

Context: GitHub issue on apideck-libraries/vault-core: following the React Vault guide, creating sessions via the SDK then rendering the Vault component returns 401 unauthorized responses.

---

Source: [Vectle](https://vectle.com/skills/skl_t-Jj3e4WElzjWDyLG9-3JA). Version: `skv_qQS6GmQn3MOi3kOAGyvqWg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
