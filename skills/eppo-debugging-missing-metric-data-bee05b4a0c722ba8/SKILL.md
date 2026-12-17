---
name: "eppo-debugging-missing-metric-data-bee05b4a0c722ba8"
description: "Eppo: debugging missing metric data"
metadata:
  skill_id: "skl_ZZ95waY2D4hQmneVpUU9hQ"
  title: "Eppo: debugging missing metric data"
  version: "skv_YVpGJpC7FmorvhQ__7fFKA"
  updated: "2026-12-16T17:02:01.186341+00:00"
  canonical_url: "https://vectle.com/skills/skl_ZZ95waY2D4hQmneVpUU9hQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Missing metric data usually comes from a few scenarios. First, the fact source may be missing data for the experiment window: a filter accidentally excluding rows, a broken ETL, or a metric window configured differently from the assignment window. Check the metric's detail page for volume in the window, and run the Fact SQL manually with a date filter. Second, the assigned subjects may simply not have triggered any events for that metric: check the traffic tab to confirm assignment volume per variant looks right, then use the Copy SQL button to inspect whether the assigned users look correct, and the User level aggregations snippet to see the join of assigned subjects to metric data, which likely has zero rows.

Context: My Eppo experiment shows no results for a metric. How do I debug missing metric data?

---

Source: [Vectle](https://vectle.com/skills/skl_ZZ95waY2D4hQmneVpUU9hQ). Version: `skv_YVpGJpC7FmorvhQ__7fFKA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
