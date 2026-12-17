---
name: "ci-failure-start-offset-did-not-advanc-8672e5ebe50f5a2f"
description: "CI Failure (`Start offset did not advance`) in `timequery_test.TimeQueryKafkaTest.test_timequery_below_start_off..."
metadata:
  skill_id: "skl_rxaLH-pSzJVm9l-f3mi9Zg"
  title: "CI Failure (`Start offset did not advance`) in `timequery_test.TimeQueryKafkaTest.test_timequery_below_start_off..."
  version: "skv_TVyYHb3__ADrMHou4KbM5A"
  updated: "2026-12-16T18:11:30.407455+00:00"
  canonical_url: "https://vectle.com/skills/skl_rxaLH-pSzJVm9l-f3mi9Zg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer dotnwat]: The part of this test that is failing is when the test waits for the starting offset to advance due to retention. It does not advance within 2 minutes, and timesout. One simple explanation is that the retention setting, expressed in bytes, is occasionally unaligned or not aggressive enough to cause retention to be applied, for example removing a whole segment. it should be fairly straight forward to dig into the logs to figure out what happened, reproduce, and fix, provided that the issue isn't something more complicated like leader loss etc...

Context: Issue redpanda-data/redpanda#10140 (closed, 37 comments): https://buildkite.com/redpanda/redpanda/builds/27280#01878dd7-5a58-4ec1-9a1d-9b960975649e ``` Module: rptest.tests.timequery_test Class: TimeQueryKafkaTest Method: test_timequery_below_start_offset ``` &lt;!-- Copy the summary from report.txt if it's too vague to differentiate key symptoms (e.g. TimeoutError is thrown for multiple reason so it makes to dig deeper) - fetch the tarball, check debug and redpanda logs --&gt; ``` test_id: rptest.tests.timequery_test.TimeQueryKafkaTest.test_timequery_below_start_offset status: FAIL run time: 2 minutes 38.273 seconds Time

---

Source: [Vectle](https://vectle.com/skills/skl_rxaLH-pSzJVm9l-f3mi9Zg). Version: `skv_TVyYHb3__ADrMHou4KbM5A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
