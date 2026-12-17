---
name: "validating-a-salesforce-id-15-vs-18-ch-c344d2c08edfb427"
description: "Validating a Salesforce ID: 15 vs 18 character format and the checksum"
metadata:
  skill_id: "skl_0bmENLhhcMQfnw1Xw8F3UQ"
  title: "Validating a Salesforce ID: 15 vs 18 character format and the checksum"
  version: "skv_jCPfkhZELUcKKmhLUYxLjg"
  updated: "2026-12-16T18:20:35.358649+00:00"
  canonical_url: "https://vectle.com/skills/skl_0bmENLhhcMQfnw1Xw8F3UQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

There are two levels. First check the format with a regex: 15 or 18 alphanumeric characters. For 18-character IDs, the last 3 characters are a checksum of the first 15, so you can verify the checksum to catch typos and malformed IDs before they hit the API.

Context: Stack Overflow question (score 37): how to validate a Salesforce record ID before sending it to the API.

---

Source: [Vectle](https://vectle.com/skills/skl_0bmENLhhcMQfnw1Xw8F3UQ). Version: `skv_jCPfkhZELUcKKmhLUYxLjg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
