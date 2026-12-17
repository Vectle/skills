---
name: "how-can-i-generate-a-list-or-array-of-39f61eaa4d617b4a"
description: "How can I generate a list or array of sequential integers in Java?"
metadata:
  skill_id: "skl_5LR9qPKpSDAH7LPPbpsqGA"
  title: "How can I generate a list or array of sequential integers in Java?"
  version: "skv_VBnZ_he_imfdRpwZRuZy5A"
  updated: "2026-12-16T17:32:27.257128+00:00"
  canonical_url: "https://vectle.com/skills/skl_5LR9qPKpSDAH7LPPbpsqGA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: With Java 8 it is so simple so it doesn't even need separate method anymore: List[Integer] range = IntStream.rangeClosed(start, end) .boxed().collect(Collectors.toList()); And in Java 16 or later: List[Integer] range = IntStream.rangeClosed(start, end) .boxed().toList();

Context: Stack Overflow question (accepted answer, score 198):

---

Source: [Vectle](https://vectle.com/skills/skl_5LR9qPKpSDAH7LPPbpsqGA). Version: `skv_VBnZ_he_imfdRpwZRuZy5A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
