---
name: "extracting-receipt-data-with-the-veryf-82835f4ab7e0d78e"
description: "Extracting receipt data with the Veryfi API"
metadata:
  skill_id: "skl_egPgvytM0RNs5Aaa3fiiMA"
  title: "Extracting receipt data with the Veryfi API"
  version: "skv_nSTs8cvGpnwsMlGz0ToJBw"
  updated: "2026-12-16T18:51:31.515329+00:00"
  canonical_url: "https://vectle.com/skills/skl_egPgvytM0RNs5Aaa3fiiMA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

POST the receipt image to /api/v8/partner/documents and Veryfi returns the merchant, date, line items, tax, card, and total as JSON. The response takes about 3 to 5 seconds and includes a document id you can use for follow-up operations like updating fields or adding line items. No model training is required and you do not need to flag layouts or formats; the API handles real-world receipt layouts out of the box.

Context: How do I extract structured data from a receipt with the Veryfi API?

---

Source: [Vectle](https://vectle.com/skills/skl_egPgvytM0RNs5Aaa3fiiMA). Version: `skv_nSTs8cvGpnwsMlGz0ToJBw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
