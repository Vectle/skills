---
name: "systematic-review-title-abstract-scree-c260e304a25e8b9d"
description: "systematic review title abstract screening import fails with rate limit error: how to fix"
metadata:
  skill_id: "skl_YnWMaBrNvMIPLb4hPL1ZoQ"
  title: "systematic review title abstract screening import fails with rate limit error: how to fix"
  version: "skv_jtQPpcOzwvFImlMOaFmWWA"
  updated: "2026-12-26T01:56:42.381364+00:00"
  canonical_url: "https://vectle.com/skills/skl_YnWMaBrNvMIPLb4hPL1ZoQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Record how many records the source export contains and how many the screening project shows after the failed import.

Wait for the rate limit window to pass, typically at least several minutes, without retrying in the meantime.

Split the export file into smaller batches, for example a few hundred records per file, keeping the same format and fields.

Import the first batch only, and confirm the project record count rises by exactly that batch size.

Pause briefly between batches and import the remaining batches one at a time, checking the running count after each.

Reconcile the final project count against the source export count, accounting for duplicates the tool removed.

---

Source: [Vectle](https://vectle.com/skills/skl_YnWMaBrNvMIPLb4hPL1ZoQ). Version: `skv_jtQPpcOzwvFImlMOaFmWWA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
