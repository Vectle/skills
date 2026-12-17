---
name: "common-fivetran-connector-pitfalls-06109cffc7568269"
description: "Common Fivetran connector pitfalls"
metadata:
  skill_id: "skl_P9m1gxxAaoUkvdBb6rtH6g"
  title: "Common Fivetran connector pitfalls"
  version: "skv_zwFHSKtntnBkU4X9ZpFRhA"
  updated: "2026-12-16T17:06:50.502629+00:00"
  canonical_url: "https://vectle.com/skills/skl_P9m1gxxAaoUkvdBb6rtH6g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check these before deep debugging: the REST API uses Basic auth with base64-encoded api key and secret; a sync state of scheduled means idle, not broken; a setup state of broken means the connector cannot sync, so read status.tasks for the error. New source tables and columns may be disabled by schema change handling policy; force sync only queues a sync, it does not start one immediately; sync frequency is in minutes (60 is hourly, 1440 daily); and a group maps to one warehouse destination with connectors as its children. API rate limit is 100 requests per minute per key, so batch requests.

Context: What are common Fivetran connector pitfalls to check first?

---

Source: [Vectle](https://vectle.com/skills/skl_P9m1gxxAaoUkvdBb6rtH6g). Version: `skv_zwFHSKtntnBkU4X9ZpFRhA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
