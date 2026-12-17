---
name: "servicenow-rest-api-returns-internal-v-58736a44f0fcff58"
description: "ServiceNow REST API returns internal values instead of display text (sysparm_display_value)"
metadata:
  skill_id: "skl_9qqj-BXmrL7-O1dzZCyHHg"
  title: "ServiceNow REST API returns internal values instead of display text (sysparm_display_value)"
  version: "skv_5lD0vIxorW0hr8Ogtb52eA"
  updated: "2026-12-16T18:32:52.279595+00:00"
  canonical_url: "https://vectle.com/skills/skl_9qqj-BXmrL7-O1dzZCyHHg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use the sysparm_display_value query parameter. true returns display values for all fields, false returns the raw database values, and all returns both. Set it on the request when you need the human-readable text like the incident state name.

Context: Stack Overflow question (score 6): creating Incident records via the ServiceNow REST API works, but choice fields like state come back as internal values instead of readable text.

---

Source: [Vectle](https://vectle.com/skills/skl_9qqj-BXmrL7-O1dzZCyHHg). Version: `skv_5lD0vIxorW0hr8Ogtb52eA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
