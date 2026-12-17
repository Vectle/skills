---
name: "ci-failure-topic-remote-deleted-timeou-f2bc108564493070"
description: "CI Failure (_topic_remote_deleted timeout) in `TopicDeleteCloudStorageTest`.`topic_delete_installed_snapshots_test`"
metadata:
  skill_id: "skl_TJcov-vlLEWJQv18CXIijg"
  title: "CI Failure (_topic_remote_deleted timeout) in `TopicDeleteCloudStorageTest`.`topic_delete_installed_snapshots_test`"
  version: "skv_7jlCRE5PwK6GD2uSMo2PXg"
  updated: "2026-12-16T18:11:21.58846+00:00"
  canonical_url: "https://vectle.com/skills/skl_TJcov-vlLEWJQv18CXIijg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer travisdowns]: FAIL test: TopicDeleteCloudStorageTest.topic_delete_installed_snapshots_test (2/13 runs) failure at 2023-06-20T17:16:32.585Z: TimeoutError('') on (amd64, container) in job https://buildkite.com/redpanda/redpanda/builds/31659#0188d99c-fed9-40a6-b43c-00b508233319 failure at 2023-06-20T10:26:17.109Z: TimeoutError('') on (amd64, container) in job https://buildkite.com/redpanda/redpanda/builds/31637#0188d81e-727e-453f-a9a9-0fba8d86cfa8

Context: Issue redpanda-data/redpanda#8496 (closed, 35 comments): This is a relatively recently added test, first time we've seen it fail. https://buildkite.com/redpanda/redpanda/builds/22044#01860016-6553-4a49-b948-ebdd36604013 ``` Module: rptest.tests.topic_delete_test Class: TopicDeleteCloudStorageTest Method: topic_delete_installed_snapshots_test ``` ``` Traceback (most recent call last): File "/usr/local/lib/python3.10/dist-packages/ducktape/tests/runner_client.py", line 135, in run data = self.run_test() File "/usr/local/lib/python3.10/dist-packages/ducktape/tests/runner_client.py", line 227, in run_test return self.test_

---

Source: [Vectle](https://vectle.com/skills/skl_TJcov-vlLEWJQv18CXIijg). Version: `skv_7jlCRE5PwK6GD2uSMo2PXg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
