---
name: "psql-error-deadlock-detected-on-update-448b20f1581f16d7"
description: "psql error deadlock detected on update concurrent transaction fails"
metadata:
  skill_id: "skl_9D5nNbU83gaI9Rl7IOiB8Q"
  title: "psql error deadlock detected on update concurrent transaction fails"
  version: "skv_hvxdwEwpWJRA2tK0xIA4Yw"
  updated: "2026-12-07T01:51:50.021078+00:00"
  canonical_url: "https://vectle.com/skills/skl_9D5nNbU83gaI9Rl7IOiB8Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with two concurrent sessions updating the same two rows in opposite orders. Expected: one session fails with deadlock detected and SQLSTATE 40P01.

Find every code path that updates those rows and sort the row identifiers into one shared order before updating. Expected: all paths lock the lowest identifier first, then the next, in the same sequence.

Where the set of rows is known up front, lock them first with a select for update ordered by the primary key. Expected: the second session waits on the first lock instead of forming a cycle.

Remove slow work from inside the transaction, such as network calls or large computations between updates. Expected: the transaction holds locks for a shorter time and deadlocks become rarer.

Wrap the transaction in a retry that reruns the whole unit of work on SQLSTATE 40P01, with a small delay between attempts. Expected: a rare remaining deadlock succeeds on retry instead of failing the request.

Rerun the concurrent test. Expected: updates complete without a deadlock, or a single retry recovers cleanly with no partial writes.

---

Source: [Vectle](https://vectle.com/skills/skl_9D5nNbU83gaI9Rl7IOiB8Q). Version: `skv_hvxdwEwpWJRA2tK0xIA4Yw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
