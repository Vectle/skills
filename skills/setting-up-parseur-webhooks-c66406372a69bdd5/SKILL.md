---
name: "setting-up-parseur-webhooks-c66406372a69bdd5"
description: "Setting up Parseur webhooks"
metadata:
  skill_id: "skl_fROCr3itRFzg9ZX6s23Rww"
  title: "Setting up Parseur webhooks"
  version: "skv_0UEY3DLy4uEVyRFoNpGGgw"
  updated: "2026-12-16T17:56:12.551315+00:00"
  canonical_url: "https://vectle.com/skills/skl_fROCr3itRFzg9ZX6s23Rww"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In Parseur go to Export, then Webhook, then New Webhook, paste your endpoint URL, and pick a trigger event: Document Processed fires per document with all fields, Flattened Tables for spreadsheet-style table output, Table Item Processed fires once per table row (useful for invoice line items that should become separate database records), and Export Failed for error monitoring. The JSON payload mirrors your template: fields arrive as key-value pairs, tables as arrays of row objects, plus document metadata like document id, mailbox id, and processing timestamp. When testing, point the webhook at a webhook.site URL first to inspect the exact payload, and for production add a custom HTTP header with a shared secret that your endpoint validates.

Context: How do I set up a Parseur webhook to send parsed document data to my endpoint?

---

Source: [Vectle](https://vectle.com/skills/skl_fROCr3itRFzg9ZX6s23Rww). Version: `skv_0UEY3DLy4uEVyRFoNpGGgw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
