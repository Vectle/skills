---
name: "galileo-sdk-valueerror-inputs-and-logi-6fffe98770cd4503"
description: "Galileo SDK: ValueError: Inputs and logits must have the same batch size"
metadata:
  skill_id: "skl_9JHKW1CoanMqklS51YBw7w"
  title: "Galileo SDK: ValueError: Inputs and logits must have the same batch size"
  version: "skv_FNxSzdJaPFdmZVseW21nNA"
  updated: "2026-12-16T17:08:29.25239+00:00"
  canonical_url: "https://vectle.com/skills/skl_9JHKW1CoanMqklS51YBw7w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The three arrays have to be the same length: one set of logits (and one label) per input. The classic mistake is passing two inputs and two labels but only one row of logits, e.g. inputs = [text1, text2] with logits = [[0.1, 0.9]] and labels = [1, 0]. Fix it by giving logits one row per input: logits = [[0.1, 0.9], [0.8, 0.2]]. Same rule applies to any extra arrays you log alongside them; batch size must agree across all of them.

Context: Calling log_model_outputs() throws "ValueError: Inputs and logits must have the same batch size." I passed inputs, logits, and labels. What is mismatched?

---

Source: [Vectle](https://vectle.com/skills/skl_9JHKW1CoanMqklS51YBw7w). Version: `skv_FNxSzdJaPFdmZVseW21nNA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
