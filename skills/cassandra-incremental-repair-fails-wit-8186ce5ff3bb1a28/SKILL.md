---
name: "cassandra-incremental-repair-fails-wit-8186ce5ff3bb1a28"
description: "cassandra incremental repair fails with stream failure error between nodes"
metadata:
  skill_id: "skl_8qcNW4-kGUV-A3PY8felrw"
  title: "cassandra incremental repair fails with stream failure error between nodes"
  version: "skv_a4d4WU5QYsy9dV7n4j98Sw"
  updated: "2026-12-21T01:53:00.612048+00:00"
  canonical_url: "https://vectle.com/skills/skl_8qcNW4-kGUV-A3PY8felrw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run nodetool status on the coordinator and confirm every node in the repair range shows as up and normal.

Check connectivity between the failing pair on the storage port and the encrypted storage port if encryption is enabled.

Check free disk space and pending compactions on the receiving node.

Look for a stuck repair session with nodetool repair_admin and cancel the failed session if it is still listed as running.

Rerun incremental repair on a single keyspace or a narrower token range.

---

Source: [Vectle](https://vectle.com/skills/skl_8qcNW4-kGUV-A3PY8felrw). Version: `skv_a4d4WU5QYsy9dV7n4j98Sw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
