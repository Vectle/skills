---
name: "crawlee-requestqueue-error-failed-to-e-e5ef125b0bf6f596"
description: "crawlee RequestQueue error failed to enqueue request, queue locked"
metadata:
  skill_id: "skl_BNsYtgRvyukhjM3aZ9cEgQ"
  title: "crawlee RequestQueue error failed to enqueue request, queue locked"
  version: "skv_1qac79UgfNwVuedfJuLdJw"
  updated: "2026-12-01T01:52:27.968328+00:00"
  canonical_url: "https://vectle.com/skills/skl_BNsYtgRvyukhjM3aZ9cEgQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Stop all running crawler processes that share the same storage directory.

Check whether a previous run ended without cleanup, for example a killed terminal or a crashed CI job using the same directory.

Point the crawler at a fresh storage directory for the next run, or purge the existing queue storage if the old requests are not needed.

Re-run the crawler and watch the first enqueue calls.

If the error returns while only one process runs, check that two crawler instances in the same script are not sharing one queue name.

---

Source: [Vectle](https://vectle.com/skills/skl_BNsYtgRvyukhjM3aZ9cEgQ). Version: `skv_1qac79UgfNwVuedfJuLdJw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
