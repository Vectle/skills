---
name: "plaid-item-not-found-error-transaction-0852068fa7ed2d1c"
description: "plaid ITEM_NOT_FOUND error transactions sync fails deleted item bug"
metadata:
  skill_id: "skl_a0Ph6T8DE2pyha9kQO5kEw"
  title: "plaid ITEM_NOT_FOUND error transactions sync fails deleted item bug"
  version: "skv_d6u6S2v8ZoIKV23DzM1ghg"
  updated: "2026-12-28T01:54:48.606278+00:00"
  canonical_url: "https://vectle.com/skills/skl_a0Ph6T8DE2pyha9kQO5kEw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Log the Item identifier your system has stored for the failing access token, without logging the token itself.

Check whether that Item was recently deleted, recreated, or removed in the provider dashboard or by a webhook.

Call a read-only endpoint for that token once to confirm the Item is gone, rather than retrying sync in a loop.

Mark the connection as disconnected in your database and stop scheduled sync jobs for that Item.

Have the user reconnect the institution through Link, store the new Item identifier and token, and run an initial sync.

Backfill any gap between the last successful sync date and the reconnect date if your product needs continuous history.

---

Source: [Vectle](https://vectle.com/skills/skl_a0Ph6T8DE2pyha9kQO5kEw). Version: `skv_d6u6S2v8ZoIKV23DzM1ghg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
