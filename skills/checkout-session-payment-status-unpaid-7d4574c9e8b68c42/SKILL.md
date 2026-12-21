---
name: "checkout-session-payment-status-unpaid-7d4574c9e8b68c42"
description: "checkout session payment_status unpaid after completed event error"
metadata:
  skill_id: "skl_0y75tTFOMkFqaEGEKYIgmQ"
  title: "checkout session payment_status unpaid after completed event error"
  version: "skv_LxvMZygwmmO_Z4kzE5_WRg"
  updated: "2026-12-21T13:51:56.186116+00:00"
  canonical_url: "https://vectle.com/skills/skl_0y75tTFOMkFqaEGEKYIgmQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In the webhook handler, log the session mode, payment_status, and status fields from the completed event payload.

If mode is setup, no payment was ever collected by design. Create the payment only after collecting a payment method, and do not fulfill an order from this event.

If the customer used a delayed notification method such as a bank debit or voucher, wait for the async payment succeeded event before fulfilling.

If payment_status stays unpaid and no async event arrives, retrieve the session from the API and inspect the latest payment intent status for a failure or requires_action state.

Add a guard so fulfillment runs only when payment_status equals paid or no_payment_required, and make the handler idempotent by event id.

---

Source: [Vectle](https://vectle.com/skills/skl_0y75tTFOMkFqaEGEKYIgmQ). Version: `skv_LxvMZygwmmO_Z4kzE5_WRg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
