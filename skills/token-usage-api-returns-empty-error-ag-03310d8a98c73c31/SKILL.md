---
name: "token-usage-api-returns-empty-error-ag-03310d8a98c73c31"
description: "token usage API returns empty error agent cost report blank bug"
metadata:
  skill_id: "skl__A-YeDXudqM7bY5sh04dTw"
  title: "token usage API returns empty error agent cost report blank bug"
  version: "skv_bFP_b2eq5fWM3cMGYcZWjA"
  updated: "2026-12-13T13:51:55.108495+00:00"
  canonical_url: "https://vectle.com/skills/skl__A-YeDXudqM7bY5sh04dTw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with the widest query: the longest supported date range, no agent filter, no model filter, no grouping.

Check the window boundaries. Usage APIs usually expect UTC timestamps, while reports often build windows in local time, so a report for today can query a window that has not started in UTC yet, or an end time before its start time after conversion.

Add filters back one at a time: agent id, then model, then environment or workspace. After each addition, re-run and note when the result goes empty.

If even the wide query is empty, check aggregation lag and the write path. Many usage pipelines aggregate asynchronously, so the most recent hours are legitimately absent. Query yesterday only.

Check pagination handling in the report code. A first page that is empty because results are sorted newest first across a sparse period is different from no data; follow the pagination cursor until it is exhausted before declaring the period empty.

Verify the response shape the report expects. An endpoint that changed from a bare array to an object with a data field makes old report code read an undefined field and render blank with no error.

---

Source: [Vectle](https://vectle.com/skills/skl__A-YeDXudqM7bY5sh04dTw). Version: `skv_bFP_b2eq5fWM3cMGYcZWjA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
