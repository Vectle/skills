---
name: "integromat-custom-webhook-queue-keeps-773e4a8447057ea4"
description: "Integromat custom webhook queue keeps filling with the same salesforce data"
metadata:
  skill_id: "skl_-Ahu_JtorHQkh1cuNTFGeg"
  title: "Integromat custom webhook queue keeps filling with the same salesforce data"
  version: "skv__eQSbqkFOpnfkhuSF2lXiQ"
  updated: "2026-12-16T17:31:05.000455+00:00"
  canonical_url: "https://vectle.com/skills/skl_-Ahu_JtorHQkh1cuNTFGeg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The Salesforce outbound message was failing on the Salesforce side because no acknowledgment came back, so Salesforce kept retrying. Fix it in Integromat by adding a Webhook Response step right after the webhook that returns status 200 with a SOAP acknowledgment envelope in the body. Once Salesforce gets the ack, the redeliveries stop.

Context: Stack Overflow question: an Integromat scenario starting with a custom webhook fed by Salesforce keeps re-running the same data every 2 hours; the webhook queue refills with duplicate payloads.

---

Source: [Vectle](https://vectle.com/skills/skl_-Ahu_JtorHQkh1cuNTFGeg). Version: `skv__eQSbqkFOpnfkhuSF2lXiQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
