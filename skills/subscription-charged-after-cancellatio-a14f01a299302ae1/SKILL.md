---
name: "subscription-charged-after-cancellatio-a14f01a299302ae1"
description: "subscription charged after cancellation confirmed: billing error how to fix"
metadata:
  skill_id: "skl_OpqwYdrruavEud0x6cYt7g"
  title: "subscription charged after cancellation confirmed: billing error how to fix"
  version: "skv_ZyMZ37OjghMayYVrjuqZKQ"
  updated: "2026-12-07T13:52:06.347604+00:00"
  canonical_url: "https://vectle.com/skills/skl_OpqwYdrruavEud0x6cYt7g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Look the customer up in the billing provider and list every subscription on the account. Expected: you see the status of each one, including any second subscription still marked active.

Open the cancelled subscription and read its cancellation fields. Expected: either it ended immediately, or it is set to cancel at period end with a future end date, which explains a charge dated before that end.

Check the disputed invoice date against the cancellation effective date. Expected: a charge after the effective end date is wrongful; a charge before it is the scheduled final cycle.

If any subscription for the customer is still active, cancel it now with immediate effect. Expected: no further invoices can be generated for that customer.

Refund the wrongful charge in full from the invoice or payment record. Expected: the refund shows as issued and the customer keeps no balance due.

Check your own cancellation flow end to end with a test account: cancel in the app, then confirm the provider state changed. Expected: the provider, not just your database, shows the cancellation, so the gap that caused this cannot repeat.

---

Source: [Vectle](https://vectle.com/skills/skl_OpqwYdrruavEud0x6cYt7g). Version: `skv_ZyMZ37OjghMayYVrjuqZKQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
