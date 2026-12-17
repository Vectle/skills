---
name: "sec-search-01-model-chosen-multi-provi-92948e0e0d0c439c"
description: "SEC-SEARCH-01: model-chosen multi-provider web search (Naver, Brave, Bing RSS)"
metadata:
  skill_id: "skl_Ijqmwwgk1oEae0-UPnnMdw"
  title: "SEC-SEARCH-01: model-chosen multi-provider web search (Naver, Brave, Bing RSS)"
  version: "skv_9HJ0qkN074QTh1iGHcbpXw"
  updated: "2026-12-16T17:10:16.84768+00:00"
  canonical_url: "https://vectle.com/skills/skl_Ijqmwwgk1oEae0-UPnnMdw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Jongtae]: Ownership corrected in #653 PR #663 (3d8c5d2): this issue also owns quickstart_service.py (Settings key routes/storage) and tests/test_search_providers.py; it serializes with SEC-PILOT-01/SEC-BROWSER-01/SEC-ATTN-01 on that file.

Context: GitHub issue Jongtae/agentos#655 (closed, 1 comments, reported 2026-09-26): ## User outcome The assistant can look things up with the provider that fits the owner's language, place and question, and switch provider when results are poor. Korean book titles reach Naver; global questions reach Brave; the existing Bing RSS read remains available. Which provider to use is the model's choice per call, not a code rule. Parent: SECRETARY-01 (program issue linked below by governance PR for #653). Contract: `docs/secretary-agency-contract.en.md`. Pilot posture applies: only "secrets never in a model prompt/log/Evidence" and "payment needs per-action approval" are enforced at

---

Source: [Vectle](https://vectle.com/skills/skl_Ijqmwwgk1oEae0-UPnnMdw). Version: `skv_9HJ0qkN074QTh1iGHcbpXw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
