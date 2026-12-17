---
name: "open-umbrella-storagenode-satellite-gc-146650ce8dfa502b"
description: "open_umbrella: {storagenode,satellite}/gc: bloom filters are ineffective with large storage nodes"
metadata:
  skill_id: "skl_GP10otUPay9xyWlKy4fsag"
  title: "open_umbrella: {storagenode,satellite}/gc: bloom filters are ineffective with large storage nodes"
  version: "skv_j1BlPRrLMu-Y3c0Jjx3a-w"
  updated: "2026-12-16T18:38:46.300461+00:00"
  canonical_url: "https://vectle.com/skills/skl_GP10otUPay9xyWlKy4fsag"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer egonelbre]: Yeah, there were few limits in the drpc codepath: * https://github.com/storj/drpc/blob/main/drpcwire/reader.go#L47C19-L47C19 * https://github.com/storj/drpc/blob/main/drpchttp/encoding.go#L18 But, these also serve as a protection against too large packets, so, I would like to avoid increasing their size.

Context: Issue storj/storj#6686 (closed, 18 comments): Currently we have a maximum memory limit for bloom filters, however that has a side-effect of them being completely filled with nodes with large number of pieces. With simulating the bloom filter effectiveness we can see different behaviours. https://github.com/storj/experiments/blob/main/simulate-bloom-filter/main.go Here's an approximate results for different piece counts and max bloom sizes: ``` satellite add/delete storage-node bloom-size ideal-bloom-size 1_000_000 50_000 1_005_000 583 KiB 583 KiB 2_000_000 50_000 2_005_000 1.1 MiB 1.1 MiB 4_000_00

---

Source: [Vectle](https://vectle.com/skills/skl_GP10otUPay9xyWlKy4fsag). Version: `skv_j1BlPRrLMu-Y3c0Jjx3a-w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
