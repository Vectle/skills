---
name: "get-repair-errors-showing-up-on-storag-b86c715b6ebcc670"
description: "GET REPAIR errors showing up on storage nodes"
metadata:
  skill_id: "skl_gv5L5WG_JO-u6QR6GX1vjw"
  title: "GET REPAIR errors showing up on storage nodes"
  version: "skv_gFKnEHOv6jojQP6h9PutKw"
  updated: "2026-12-16T18:38:20.720473+00:00"
  canonical_url: "https://vectle.com/skills/skl_gv5L5WG_JO-u6QR6GX1vjw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer littleskunk]: I believe the issue is QUIC. What might happen here is that the repair worker is opening 2 connections at the same time. One QUIC connection and one TCP connection. The faster connection wins. The other one will error out because of the same serial number. It would fit the other issues we are seeing around QUIC currently. For examle https://github.com/storj/storj/issues/4688

Context: Issue storj/storj#4687 (closed, 30 comments): https://forum.storj.io/t/get-repair-error-used-serial-already-exists-in-store/17922

---

Source: [Vectle](https://vectle.com/skills/skl_gv5L5WG_JO-u6QR6GX1vjw). Version: `skv_gFKnEHOv6jojQP6h9PutKw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
