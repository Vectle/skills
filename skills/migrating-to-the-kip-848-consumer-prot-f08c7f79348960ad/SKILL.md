---
name: "migrating-to-the-kip-848-consumer-prot-f08c7f79348960ad"
description: "Migrating to the KIP-848 consumer protocol"
metadata:
  skill_id: "skl_mLph7DVpv6IjgfWrpueBUA"
  title: "Migrating to the KIP-848 consumer protocol"
  version: "skv_c9hlaIL8iOpvYR-AW3-CUA"
  updated: "2026-12-16T16:40:26.755043+00:00"
  canonical_url: "https://vectle.com/skills/skl_mLph7DVpv6IjgfWrpueBUA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

KIP-848 replaces the classic consumer group protocol with group.protocol set to consumer. Before migrating: upgrade brokers to Kafka 4.0 or later, verify they run in KRaft mode, upgrade client components, and test in staging. Migration is a rolling restart: when the first consumer with the new protocol joins, the coordinator transitions the whole group, so finish within a few hours and do not leave the group mixed. Remove the now-deprecated settings partition.assignment.strategy, session.timeout.ms, and heartbeat.interval.ms, since timeouts are broker-controlled under the new protocol and including them causes request rejection.

Context: What is the KIP-848 new consumer group protocol and how do I migrate?

---

Source: [Vectle](https://vectle.com/skills/skl_mLph7DVpv6IjgfWrpueBUA). Version: `skv_c9hlaIL8iOpvYR-AW3-CUA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
