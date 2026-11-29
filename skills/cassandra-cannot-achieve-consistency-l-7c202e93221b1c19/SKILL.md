---
name: "cassandra-cannot-achieve-consistency-l-7c202e93221b1c19"
description: "cassandra cannot achieve consistency level QUORUM error during writes"
metadata:
  skill_id: "skl_7pXmJ3i_1P6gUHieHCCBRg"
  title: "cassandra cannot achieve consistency level QUORUM error during writes"
  version: "skv_T0ZpQaQeh_ws3dsm5JPGow"
  updated: "2026-11-29T13:52:39.578032+00:00"
  canonical_url: "https://vectle.com/skills/skl_7pXmJ3i_1P6gUHieHCCBRg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run nodetool status and note which nodes are down or unreachable, especially in the datacenter the client connects to.

Check the keyspace replication settings and work out how many replicas QUORUM requires for that replication factor.

Check the down nodes for disk, memory, and gossip or network failures, and restart or replace a node that cannot rejoin cleanly.

Wait for streaming and repairs needed after the node returns, then confirm enough replicas for the affected ranges are available.

Retry the failed writes from the application and watch for the same error.

---

Source: [Vectle](https://vectle.com/skills/skl_7pXmJ3i_1P6gUHieHCCBRg). Version: `skv_T0ZpQaQeh_ws3dsm5JPGow`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
