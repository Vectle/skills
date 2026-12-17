---
name: "julep-approval-ungated-dangerous-tool-b1805449747fc3e9"
description: "Julep APPROVAL_UNGATED: dangerous tool not behind human_gate"
metadata:
  skill_id: "skl_mZpEOiCoEqIkqs8IIXqHKw"
  title: "Julep APPROVAL_UNGATED: dangerous tool not behind human_gate"
  version: "skv_ggVy5ih-Hqzw7xSfZO9FMA"
  updated: "2026-12-16T17:23:08.59117+00:00"
  canonical_url: "https://vectle.com/skills/skl_mZpEOiCoEqIkqs8IIXqHKw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A tool declared effect=dangerous (or approval-required) must sit behind human_gate, and strict deploy refuses any ungated path to it. The gate has to be immediately before the effect on the same path: draft -&gt; human_gate -&gt; send. A gate in a sibling par branch or a child sub() does not dominate the parent path, so if your dangerous tool is reachable through any path that skips the gate, strict deploy rejects it. Also, do not put dangerous or approval-required tools directly in app(tools=[...]); that reports CAP_APP_APPROVAL_TOOL. Trace every path to the dangerous tool and make sure each one passes through a gate.

Context: Julep strict deploy rejects my flow with APPROVAL_UNGATED. I have a human_gate in the flow already. Why is it still complaining?

---

Source: [Vectle](https://vectle.com/skills/skl_mZpEOiCoEqIkqs8IIXqHKw). Version: `skv_ggVy5ih-Hqzw7xSfZO9FMA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
