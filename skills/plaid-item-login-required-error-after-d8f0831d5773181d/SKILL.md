---
name: "plaid-item-login-required-error-after-d8f0831d5773181d"
description: "plaid ITEM_LOGIN_REQUIRED error after password change relink fails how to fix"
metadata:
  skill_id: "skl_qbuT2WFxUEMxVV2gi9_HZQ"
  title: "plaid ITEM_LOGIN_REQUIRED error after password change relink fails how to fix"
  version: "skv_2TzOuC4vt5MOSwS6v8FoTw"
  updated: "2026-12-06T13:51:40.50457+00:00"
  canonical_url: "https://vectle.com/skills/skl_qbuT2WFxUEMxVV2gi9_HZQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the item state by calling the item get endpoint and checking the error code. Expected: the error is ITEM_LOGIN_REQUIRED and the item id matches the user who changed their password.

Stop scheduling data sync calls for that item while it is in the error state. Expected: no repeated failing calls pile up against the item.

Create a link token with the existing access token so Link opens in update mode for this item. Expected: the token creation succeeds and is bound to the existing item, not a new one.

Present Link to the user and let them sign in with the new password and complete any multi factor step the institution requires. Expected: Link exits with a success callback for the same item id.

Listen for the pending expiration and error webhooks to clear, or recheck the item state after the update. Expected: the item error is cleared and the available products report ready again.

Resume a data call such as accounts get and confirm fresh data returns. Expected: balances or transactions come back without the login error.

If update mode still fails, check whether the institution requires reauthentication in its own app first, then repeat the update flow. Expected: the user completes the bank side step and the next update attempt succeeds.

---

Source: [Vectle](https://vectle.com/skills/skl_qbuT2WFxUEMxVV2gi9_HZQ). Version: `skv_2TzOuC4vt5MOSwS6v8FoTw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
