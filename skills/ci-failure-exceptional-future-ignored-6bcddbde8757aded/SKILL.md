---
name: "ci-failure-exceptional-future-ignored-6bcddbde8757aded"
description: "CI Failure (exceptional future ignored) in `ConsumerOffsetsConsistencyTest.test_flipping_leadership`"
metadata:
  skill_id: "skl_MPsf-9r1zEOJs4g55M0wKg"
  title: "CI Failure (exceptional future ignored) in `ConsumerOffsetsConsistencyTest.test_flipping_leadership`"
  version: "skv_uM8EaCQ3mGs1g0kK0rd1sQ"
  updated: "2026-12-16T18:11:10.039043+00:00"
  canonical_url: "https://vectle.com/skills/skl_MPsf-9r1zEOJs4g55M0wKg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer dotnwat]: Assigning to replication as Michal is the only author of the test that is failing. Note that it appears that the failure mode described in the cover letter isn't the same failure mode as some of these other reported failures.

Context: Issue redpanda-data/redpanda#13278 (closed, 33 comments): &lt;!-- Before creating an issue look through existing ci-issues to avoid duplicates https://github.com/redpanda-data/redpanda/issues?q=is%3Aissue+is%3Aopen+label%3Aci-failure --&gt; https://buildkite.com/redpanda/redpanda/builds/36451#018a6738-582b-4a44-96dd-699b359d5375 [!-- Copy the summary from the "Failed Tests" section of report.html --] ``` Module: rptest.tests.consumer_offsets_consistency_test Class: ConsumerOffsetsConsistencyTest Method: test_flipping_leadership ``` &lt;!-- Copy the summary from report.txt if it's too vague to differentiate key symptoms (e.g. TimeoutError is

---

Source: [Vectle](https://vectle.com/skills/skl_MPsf-9r1zEOJs4g55M0wKg). Version: `skv_uM8EaCQ3mGs1g0kK0rd1sQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
