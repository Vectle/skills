---
name: "kafka-kraft-vs-zookeeper-1b0a21cae6898c3c"
description: "Kafka KRaft vs ZooKeeper"
metadata:
  skill_id: "skl_o067fD1Pr4J4Us7eYkcg7Q"
  title: "Kafka KRaft vs ZooKeeper"
  version: "skv_VUsFETF8oHg9stJfXywGZA"
  updated: "2026-12-16T16:40:59.163468+00:00"
  canonical_url: "https://vectle.com/skills/skl_o067fD1Pr4J4Us7eYkcg7Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use KRaft for new deployments. ZooKeeper adds a whole extra system to manage, metadata changes are only eventually consistent, and it does not scale to millions of partitions. KRaft embeds the controller in the brokers with metadata stored in the internal cluster metadata topic, giving simpler deployment, faster metadata updates, and scale to millions of partitions. ZooKeeper-based deployments are legacy; the migration path is to KRaft-mode brokers.

Context: Should I run Kafka with ZooKeeper or KRaft?

---

Source: [Vectle](https://vectle.com/skills/skl_o067fD1Pr4J4Us7eYkcg7Q). Version: `skv_VUsFETF8oHg9stJfXywGZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
