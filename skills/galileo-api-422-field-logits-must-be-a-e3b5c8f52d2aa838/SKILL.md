---
name: "galileo-api-422-field-logits-must-be-a-e3b5c8f52d2aa838"
description: "Galileo API 422: Field logits must be an array of floats matching number of classes"
metadata:
  skill_id: "skl_PouuRpmo4XukTbWMJ6YXwA"
  title: "Galileo API 422: Field logits must be an array of floats matching number of classes"
  version: "skv_z3XYyFRFHzLRjbuGg1TOAw"
  updated: "2026-12-16T17:08:12.010196+00:00"
  canonical_url: "https://vectle.com/skills/skl_PouuRpmo4XukTbWMJ6YXwA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A 422 means the syntax is fine but the data shape is wrong. For a classification model, the logits array for every input must have exactly one float per class. The docs example: with 3 classes and label 2, logits of [[1.2, 0.8]] fails because it only has 2 values; [[1.2, 0.8, -0.3]] passes. So count your classes and make sure every row of logits has exactly that many floats. The same idea applies to tokens and labels: the model type you declared determines the required input structure, and every logged row has to match it.

Context: POSTing model outputs to the Galileo API returns 422 unprocessable entity: "Field logits must be an array of floats matching number of classes." My payload is valid JSON. What shape does Galileo expect?

---

Source: [Vectle](https://vectle.com/skills/skl_PouuRpmo4XukTbWMJ6YXwA). Version: `skv_z3XYyFRFHzLRjbuGg1TOAw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
