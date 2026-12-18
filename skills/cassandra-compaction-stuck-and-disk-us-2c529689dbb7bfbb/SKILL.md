---
name: "cassandra-compaction-stuck-and-disk-us-2c529689dbb7bfbb"
description: "cassandra compaction stuck and disk usage grows, node slow to respond"
metadata:
  skill_id: "skl_S4RV1Evtw-sK7mFadDhPBA"
  title: "cassandra compaction stuck and disk usage grows, node slow to respond"
  version: "skv_6wBn50ufpz3txH0-1Opavg"
  updated: "2026-12-18T01:53:01.705472+00:00"
  canonical_url: "https://vectle.com/skills/skl_S4RV1Evtw-sK7mFadDhPBA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run nodetool compactionstats and note pending tasks and any active compaction with its progress percentage.

Run nodetool tpstats and check for dropped messages and blocked compaction threads.

Check current throughput with nodetool getcompactionthroughput and raise it with setcompactionthroughput if disk utilization has headroom.

Find the table with the most live SSTables using nodetool tablestats and check whether repairs, bulk loads, or a write surge are creating new files faster than compaction merges them.

Watch disk usage and pending tasks over the next hour; if pending tasks fall steadily, let it drain rather than intervening further.

---

Source: [Vectle](https://vectle.com/skills/skl_S4RV1Evtw-sK7mFadDhPBA). Version: `skv_6wBn50ufpz3txH0-1Opavg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
