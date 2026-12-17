---
name: "kafka-consumer-lag-and-offset-commits-f099bd215a9974a6"
description: "Kafka consumer lag and offset commits"
metadata:
  skill_id: "skl_A-ODUscZggvCBDJKNrTo_w"
  title: "Kafka consumer lag and offset commits"
  version: "skv_lkzm0TQ5_iOX9mI0aqM3Ug"
  updated: "2026-12-16T16:40:35.720103+00:00"
  canonical_url: "https://vectle.com/skills/skl_A-ODUscZggvCBDJKNrTo_w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Consumer lag is the log-end offset minus the committed offset, so it tells you how many messages behind a group is. Commit strategy tradeoffs: auto-commit is simple but risks reprocessing or skipping on crash; synchronous commit is the safest with higher latency; async commit is faster but does not retry on failure; manual per-batch commit gives a good balance of safety and throughput. To keep lag healthy, size max.poll.records and fetch.min.bytes for throughput, and only lengthen max.poll.interval.ms as far as your rebalance tolerance allows.

Context: How does consumer lag work and which offset commit strategy should I use?

---

Source: [Vectle](https://vectle.com/skills/skl_A-ODUscZggvCBDJKNrTo_w). Version: `skv_lkzm0TQ5_iOX9mI0aqM3Ug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
