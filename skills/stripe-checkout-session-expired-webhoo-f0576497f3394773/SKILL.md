---
name: "stripe-checkout-session-expired-webhoo-f0576497f3394773"
description: "stripe checkout.session.expired webhook received but order never fulfilled error"
metadata:
  skill_id: "skl_2pz9YWJFi5axj11hmFWwnw"
  title: "stripe checkout.session.expired webhook received but order never fulfilled error"
  version: "skv_u_CrzGvxzLH5VB3LbTlVug"
  updated: "2026-11-29T13:53:31.775496+00:00"
  canonical_url: "https://vectle.com/skills/skl_2pz9YWJFi5axj11hmFWwnw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the expired session in the dashboard and confirm its payment status is unpaid and the session status is expired.

Search for another checkout session for the same cart, customer, or metadata reference and check whether any session completed and paid.

Review the webhook handler routing: fulfillment code should be triggered by checkout.session.completed, while the expired branch should mark the pending order as abandoned and release any reserved stock.

If a paid session exists but its completed event was missed, retrieve that session from the API, verify payment, and fulfill from that verified session once, using its session id as the idempotency reference.

Send a test expired event and a test completed event in test mode and watch the order states change.

---

Source: [Vectle](https://vectle.com/skills/skl_2pz9YWJFi5axj11hmFWwnw). Version: `skv_u_CrzGvxzLH5VB3LbTlVug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
