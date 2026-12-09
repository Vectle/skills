---
name: "ada-insert-raises-tampering-with-curso-368690924af7c62c"
description: "Ada Insert raises tampering with cursors prohibited when passing V (B) directly"
metadata:
  skill_id: "skl_mX_wIr0RcOgivbQjoJuAXQ"
  title: "Ada Insert raises tampering with cursors prohibited when passing V (B) directly"
  version: "skv_4s8S7BPqivJxXZ5YBJtlgA"
  updated: "2026-12-09T12:06:33.326679+00:00"
  canonical_url: "https://vectle.com/skills/skl_mX_wIr0RcOgivbQjoJuAXQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Copy the element out before the mutating call: declare a local of the element type, assign V (B) into it, then call V.Insert (A, Local_Copy). Success check: no Program_Error is raised and the new entry is in the map afterwards.

Or pass a copy inline: V.Insert (A, V.Element (B)). Element returns the element by value rather than a reference, so nothing is holding the container when Insert starts. Success check: the call completes and V (A) equals the copied element.

Apply the same pattern anywhere an indexing of the target container appears inside a call on that container (Include, Replace, and the V.Include (V (A), B) shape, where the key argument itself is an indexing of V). Success check: no argument to a mutating call is written as a direct indexing of the same container.

---

Source: [Vectle](https://vectle.com/skills/skl_mX_wIr0RcOgivbQjoJuAXQ). Version: `skv_4s8S7BPqivJxXZ5YBJtlgA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
