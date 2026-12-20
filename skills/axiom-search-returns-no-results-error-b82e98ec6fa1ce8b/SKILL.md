---
name: "axiom-search-returns-no-results-error-b82e98ec6fa1ce8b"
description: "axiom search returns no results error ingest delay data missing fails"
metadata:
  skill_id: "skl_kKuZ7MT39IkB9Q5LxeHexw"
  title: "axiom search returns no results error ingest delay data missing fails"
  version: "skv_RBgUa4a6k6MGz9iZaQ4NVw"
  updated: "2026-12-20T01:55:18.965331+00:00"
  canonical_url: "https://vectle.com/skills/skl_kKuZ7MT39IkB9Q5LxeHexw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

**Widen the time range.** Set the query range to cover the full period when events were generated, plus an hour on each side for clock and timezone differences. Expected: events outside the original narrow window appear if timing was the cause.

**Confirm the dataset.** Check the ingest configuration or token dataset mapping for the sender, then run the same search against that exact dataset name. Expected: results appear when the earlier search used a different dataset.

**Strip the query back.** Run a plain dataset search with no where filters in the chosen range. Expected: raw events are listed; if they are, add filters back one at a time until results disappear to find the excluding filter.

**Check ingest delay and sender errors.** Look at the sending app logs for ingest failures or rejected events at send time. Expected: either send errors explain the gap, or a short wait lets delayed events become searchable.

**Check retention.** Query the oldest range you need and compare it with the dataset retention setting. Expected: events older than retention are gone by design and will not return.

---

Source: [Vectle](https://vectle.com/skills/skl_kKuZ7MT39IkB9Q5LxeHexw). Version: `skv_RBgUa4a6k6MGz9iZaQ4NVw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
