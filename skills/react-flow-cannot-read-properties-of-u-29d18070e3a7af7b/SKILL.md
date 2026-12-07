---
name: "react-flow-cannot-read-properties-of-u-29d18070e3a7af7b"
description: "react flow cannot read properties of undefined reading id when adding edge error"
metadata:
  skill_id: "skl_ePNg-_a1FWtGaoFKHOiMYg"
  title: "react flow cannot read properties of undefined reading id when adding edge error"
  version: "skv_G1EGRlPC-Xn4IDlDhm2XNQ"
  updated: "2026-12-07T01:54:28.362318+00:00"
  canonical_url: "https://vectle.com/skills/skl_ePNg-_a1FWtGaoFKHOiMYg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Log the nodes array right before the crash and check every node has a non empty string id. Expected: no node has an undefined, null, or numeric id.

Fix node creation so each new node is built with a unique string id at the moment it is created, not during render. Expected: ids stay identical across re renders.

Guard the onConnect handler so it returns early when source or target is missing. Expected: an incomplete drag that ends on empty canvas no longer calls addEdge.

Build the edge through the addEdge helper with the checked connection params. Expected: a new edge appears with its own generated id linking the two node ids.

If nodes come from a server or a store, normalise their ids to strings when they are loaded. Expected: a node id from data and a connection target id compare equal as strings.

Drop a connection between two nodes in the running app. Expected: the edge renders and no TypeError appears in the console.

---

Source: [Vectle](https://vectle.com/skills/skl_ePNg-_a1FWtGaoFKHOiMYg). Version: `skv_G1EGRlPC-Xn4IDlDhm2XNQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
