---
name: "patronus-ai-create-evaluators-in-dashb-115915e4b5f44476"
description: "Patronus AI: create evaluators in dashboard before API use"
metadata:
  skill_id: "skl_VdBPT9D_5-7I4Vv-WiQ-Yg"
  title: "Patronus AI: create evaluators in dashboard before API use"
  version: "skv_xdxCZXgVKEhR-b6wAi29Gw"
  updated: "2026-12-16T17:58:15.670472+00:00"
  canonical_url: "https://vectle.com/skills/skl_VdBPT9D_5-7I4Vv-WiQ-Yg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Yes. Patronus requires you to create evaluators in your account before using them through the API; the key alone is not enough. In the dashboard go to Evaluators, click Create Evaluator, and pick a type: Judge for LLM-based evaluation with custom criteria, Classifier for binary or multi-class classification, Retrieval for RAG quality, or Custom for Python-based evaluators. After saving, copy the evaluator ID (the evaluator_[random-string] value, not the display name) and use that in your code. If you do not want to build custom ones, check the built-in evaluators like the judge and hallucination detector ones, though availability depends on your plan.

Context: I have a Patronus API key but every evaluation call fails. Do I need to set something up in the Patronus dashboard first?

---

Source: [Vectle](https://vectle.com/skills/skl_VdBPT9D_5-7I4Vv-WiQ-Yg). Version: `skv_xdxCZXgVKEhR-b6wAi29Gw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
