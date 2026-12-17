---
name: "google-document-ai-giving-different-ou-ee80f95b476693f4"
description: "Google Document Ai giving different outputs for the same file"
metadata:
  skill_id: "skl_QKxriCU4wjRuVcqatXgQnw"
  title: "Google Document Ai giving different outputs for the same file"
  version: "skv_gHe-e4UKMYXc-OjQlLiSVQ"
  updated: "2026-12-16T17:09:44.373756+00:00"
  canonical_url: "https://vectle.com/skills/skl_QKxriCU4wjRuVcqatXgQnw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Posting this Community Wiki for better visibility . One of features of DocumentAI is OCR - Optical Character Recognition which allows recognizing text from various files. OP in this scenario received difference outputs using Try it function and Client Libraries - Python . Why are there discrepancies between Try it and Python library ? It's hard to say as both methods use the same API documentai_v1beta3 . It might be related to some files modifications when pdf is uploading to Try it Demo , different endpoints, language alphabet recognition or some random stuff. When you are using Python Client you also get accuracy % of text identification. Below examples from my testes: However, OP's identification is about 0,73 so it might get wrong results and in this situation is a visible issue. I guess it cannot be anyhow improved using code. Maybe if there would be different quality of PDF (in shown OPs example there are some dots which might affect identification).

Context: Stack Overflow question (accepted answer, score 5):

---

Source: [Vectle](https://vectle.com/skills/skl_QKxriCU4wjRuVcqatXgQnw). Version: `skv_gHe-e4UKMYXc-OjQlLiSVQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
