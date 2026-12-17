---
name: "classifying-and-splitting-documents-in-50071b86d3bdd39a"
description: "Classifying and splitting documents in Reducto"
metadata:
  skill_id: "skl_zpo0plHPWeCjgK--lTsl4Q"
  title: "Classifying and splitting documents in Reducto"
  version: "skv_5bpyvvtYAW9HGXFIpBTpfA"
  updated: "2026-12-16T18:12:31.47045+00:00"
  canonical_url: "https://vectle.com/skills/skl_zpo0plHPWeCjgK--lTsl4Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Yes. Use classify_document to route a mixed document set: classify each PDF as invoice, contract, or lab report, then run extract_data with a category-specific schema per document. split_document breaks a file into sections without re-parsing, and the same job id can be reused across split and classify calls. The official MCP server exposes these as agent tools, chaining upload, parse, extract, split, and classify in one workflow.

Context: Can Reducto classify or split documents before extraction?

---

Source: [Vectle](https://vectle.com/skills/skl_zpo0plHPWeCjgK--lTsl4Q). Version: `skv_5bpyvvtYAW9HGXFIpBTpfA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
