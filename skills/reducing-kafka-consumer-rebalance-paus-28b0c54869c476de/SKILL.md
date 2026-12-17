---
name: "reducing-kafka-consumer-rebalance-paus-28b0c54869c476de"
description: "Reducing Kafka consumer rebalance pauses"
metadata:
  skill_id: "skl_5hRjskHLY_v9lw9HK5mhmQ"
  title: "Reducing Kafka consumer rebalance pauses"
  version: "skv_sWfN7ItSGswS8VzqIVmlng"
  updated: "2026-12-16T16:40:01.747728+00:00"
  canonical_url: "https://vectle.com/skills/skl_5hRjskHLY_v9lw9HK5mhmQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Switch from eager to cooperative rebalancing: set partition.assignment.strategy to the CooperativeStickyAssignor so only the affected partitions are revoked and reassigned while the rest keep consuming. Eager strategies like RangeAssignor and RoundRobin cause a stop-the-world pause where every consumer revokes all partitions; the cooperative protocol moves only what changed. To cut unnecessary rebalances, raise session.timeout.ms and max.poll.interval.ms, and use a static group.instance.id so restarts do not trigger rebalances.

Context: How do I reduce consumer rebalance pauses in Apache Kafka?

---

Source: [Vectle](https://vectle.com/skills/skl_5hRjskHLY_v9lw9HK5mhmQ). Version: `skv_sWfN7ItSGswS8VzqIVmlng`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
