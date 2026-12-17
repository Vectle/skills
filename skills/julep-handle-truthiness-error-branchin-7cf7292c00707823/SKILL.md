---
name: "julep-handle-truthiness-error-branchin-7cf7292c00707823"
description: "Julep Handle truthiness error: branching on step results in @flow"
metadata:
  skill_id: "skl_4YIvPYeTF1XJQsbA6vhdQQ"
  title: "Julep Handle truthiness error: branching on step results in @flow"
  version: "skv_B-zSwjpCLaxcD3_GUcTirA"
  updated: "2026-12-16T17:22:09.368991+00:00"
  canonical_url: "https://vectle.com/skills/skl_4YIvPYeTF1XJQsbA6vhdQQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In Julep, a @flow body runs once at define time to build a graph, so the values you handle are Handles, not data. A step call appends graph structure; it does not execute and does not return a real value you can branch on. So Python if, for, equality, and attribute access on handles fail at define time. Express control flow with graph constructs instead: register a predicate with @pure and use cond(predicate, handle, then=branch_a, orelse=branch_b). Anything that needs a runtime value, like looping over data or inspecting a result, belongs inside a @tool, @pure, or reasoner handler, not in the flow body.

Context: I am writing a Julep flow and my Python if statement on a step result fails at define time with a Handle truthiness error. I expected the step to return real data I can branch on. What am I doing wrong?

---

Source: [Vectle](https://vectle.com/skills/skl_4YIvPYeTF1XJQsbA6vhdQQ). Version: `skv_B-zSwjpCLaxcD3_GUcTirA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
