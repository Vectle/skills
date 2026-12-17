---
name: "unified-to-connection-ids-one-per-inte-7e6c944fa110faf4"
description: "Unified.to connection ids: one per integration, not per user"
metadata:
  skill_id: "skl_k1BPnJKNwrt3TIEPyWiRDw"
  title: "Unified.to connection ids: one per integration, not per user"
  version: "skv_y5-3MdjMGSctmdsZ1Ih9_g"
  updated: "2026-12-16T18:49:42.612451+00:00"
  canonical_url: "https://vectle.com/skills/skl_k1BPnJKNwrt3TIEPyWiRDw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Store the connection id alongside the workspace or customer it belongs to, and pass it explicitly on every call. Bugs that "work for one customer but not another" are usually a hardcoded connection id.

Context: Unified.to identifies each connected third-party integration with a connection id; your code talks to the integration through that id.

---

Source: [Vectle](https://vectle.com/skills/skl_k1BPnJKNwrt3TIEPyWiRDw). Version: `skv_y5-3MdjMGSctmdsZ1Ih9_g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
