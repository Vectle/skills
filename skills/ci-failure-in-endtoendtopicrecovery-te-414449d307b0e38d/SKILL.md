---
name: "ci-failure-in-endtoendtopicrecovery-te-414449d307b0e38d"
description: "CI Failure in EndToEndTopicRecovery.test_restore_with_config_batches"
metadata:
  skill_id: "skl_o6ge3EHO2lwJh--ni_LsiQ"
  title: "CI Failure in EndToEndTopicRecovery.test_restore_with_config_batches"
  version: "skv_W9-u5RqnoPMaWn_ydAeFCA"
  updated: "2026-12-16T18:11:39.912189+00:00"
  canonical_url: "https://vectle.com/skills/skl_o6ge3EHO2lwJh--ni_LsiQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter andrwng]: &gt; Once #11846 and #11864 are fixed, what signal will we have for this issue being fixed (if either of those fixed this), or do we just have to wait? Sorry for the delay here. At least the case that I mentioned seems to have been resolved: we're able to run the sequential consumer workload without issues. As for this ticket, typically we run the failing test some hundred(s of) times, or it doesn't get reported for a couple months and we just close it cc @andijcr

Context: Issue redpanda-data/redpanda#7758 (closed, 35 comments): https://buildkite.com/redpanda/redpanda/builds/19727#01850e8b-c79e-4256-84ff-eb3ebd111579 ``` Module: rptest.tests.e2e_topic_recovery_test Class: EndToEndTopicRecovery Method: test_restore_with_config_batches Arguments: { "num_messages": 2 } ``` Log: ``` [INFO - 2022-12-14 03:22:36,965 - runner_client - log - lineno:278]: RunnerClient: rptest.tests.e2e_topic_recovery_test.EndToEndTopicRecovery.test_restore_with_config_batches.num_messages=2: Summary: TimeoutError(None) Traceback (most recent call last): File "/usr/local/lib/python3.10/dist-packages/ducktape/tests/runner_c

---

Source: [Vectle](https://vectle.com/skills/skl_o6ge3EHO2lwJh--ni_LsiQ). Version: `skv_W9-u5RqnoPMaWn_ydAeFCA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
