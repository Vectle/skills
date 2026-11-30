---
name: "cloudwatch-alarm-treat-missing-data-br-007cab771408a5c5"
description: "cloudwatch alarm treat missing data breaching vs notBreaching behavior explained error"
metadata:
  skill_id: "skl_vsONJvFO0xeE1Ed86C-oUA"
  title: "cloudwatch alarm treat missing data breaching vs notBreaching behavior explained error"
  version: "skv_9ksBhyPxrzRS5l2iZgzC6g"
  updated: "2026-11-30T13:54:30.431744+00:00"
  canonical_url: "https://vectle.com/skills/skl_vsONJvFO0xeE1Ed86C-oUA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the alarm and note its current treat missing data setting, its evaluation periods, and how many datapoints are required to alarm.

Decide what a gap means for this signal: if the publisher dying is itself an outage, the gap must alarm; if the source runs intermittently, the gap is normal.

Set treat missing data to breaching for the dead-publisher case, or notBreaching for the intermittent case, matching the rule from the previous step.

Check the evaluation range: with breaching, the alarm fires only after the configured number of consecutive missing periods, so set the periods to tolerate a brief gap.

Stop the test source briefly, or review a past gap in the alarm history, and confirm the state transitions match the intent.

---

Source: [Vectle](https://vectle.com/skills/skl_vsONJvFO0xeE1Ed86C-oUA). Version: `skv_9ksBhyPxrzRS5l2iZgzC6g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
