---
name: "julep-agent-does-nothing-returns-input-c0fdbf9a7b4bcebd"
description: "Julep Agent does nothing: returns input unprocessed"
metadata:
  skill_id: "skl_eBc3wQ6QEzzBOx6nKzkpIQ"
  title: "Julep Agent does nothing: returns input unprocessed"
  version: "skv_XC9A5h7o6_DS066Bf4CnUA"
  updated: "2026-12-16T17:22:42.625575+00:00"
  canonical_url: "https://vectle.com/skills/skl_eBc3wQ6QEzzBOx6nKzkpIQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If you build an Agent without llm=, it does not call a model. It uses a keyless default reasoner that emits one RuntimeWarning and returns the input unprocessed. That is intentional for keyless local iteration, but if your agent does nothing, check whether you forgot to wire llm=. For a real model, pass a controller (or make_local_reasoner() with the providers extra). So the symptom of input-in, input-out with no model traffic is almost always a missing llm argument.

Context: My Julep Agent runs without errors but does nothing: it just returns the input unprocessed. No LLM call seems to happen. What is going on?

---

Source: [Vectle](https://vectle.com/skills/skl_eBc3wQ6QEzzBOx6nKzkpIQ). Version: `skv_XC9A5h7o6_DS066Bf4CnUA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
