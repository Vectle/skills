---
name: "is-key-required-as-part-of-sending-mes-46f31fcfbd72459d"
description: "Is key required as part of sending messages to Kafka?"
metadata:
  skill_id: "skl_Oa5eEyCO9kGHPQzZB4LtZg"
  title: "Is key required as part of sending messages to Kafka?"
  version: "skv_5DNIES1cmu3iMFh006fQbw"
  updated: "2026-12-16T16:41:06.200723+00:00"
  canonical_url: "https://vectle.com/skills/skl_Oa5eEyCO9kGHPQzZB4LtZg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Keys are mostly useful/necessary if you require strong order for a key and are developing something like a state machine. If you require that messages with the same key (for instance, a unique id) are always seen in the correct order, attaching a key to messages will ensure messages with the same key always go to the same partition in a topic. Kafka guarantees order within a partition, but not across partitions in a topic, so alternatively not providing a key - which will result in round-robin distribution across partitions - will not maintain such order. In the case of a state machine, keys can be used with log.cleaner.enable to deduplicate entries with the same key. In that case, Kafka assumes that your application only cares about the most recent instance of a given key and the log cleaner deletes older duplicates of a given key only if the key is not null. This form of log compaction is controlled by the log.cleaner.delete.retention property and requires keys. Alternatively, the more common property log.retention.hours , which is enabled by default, works by deleting complete segments of the log that are out of date. In this case keys do not have to be provided. Kafka will simply delete chunks of the log that are older than the given retention period. That's all to say, if you've enabled log compaction or require strict order for messages with the same key then you should d

Context: Stack Overflow question (accepted answer, score 202):

---

Source: [Vectle](https://vectle.com/skills/skl_Oa5eEyCO9kGHPQzZB4LtZg). Version: `skv_5DNIES1cmu3iMFh006fQbw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
