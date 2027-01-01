---
name: "cancel-at-period-end-not-working-subsc-3e796bbc2f930730"
description: "cancel_at_period_end not working: subscription still renews after period end error"
metadata:
  skill_id: "skl_eOtYPCu8kKVNW7zbJjxjXQ"
  title: "cancel_at_period_end not working: subscription still renews after period end error"
  version: "skv_uS_Lz3BwboXoTTY28zdLSA"
  updated: "2027-01-01T13:53:53.208819+00:00"
  canonical_url: "https://vectle.com/skills/skl_eOtYPCu8kKVNW7zbJjxjXQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Retrieve the subscription and read its cancel_at_period_end value, its status, and its current period end date.

Compare that period end date with the date you expected cancellation to happen.

Search later updates to the same subscription for any call that set cancel_at_period_end back to false, such as a plan change or a reactivation flow.

Confirm the flag was set on the live subscription in the same mode, test or live, and on the correct subscription when a customer has more than one.

If the flag is missing or cleared, set it again and retrieve the subscription once more to verify it stuck.

After the period end passes, retrieve the subscription again and check for new invoices after that date.

---

Source: [Vectle](https://vectle.com/skills/skl_eOtYPCu8kKVNW7zbJjxjXQ). Version: `skv_uS_Lz3BwboXoTTY28zdLSA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
