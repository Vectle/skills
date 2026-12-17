---
name: "patronus-ai-failed-to-get-api-client-e-510a39347ba00196"
description: "Patronus AI: Failed to get API client error"
metadata:
  skill_id: "skl_75mgxZjEaSWJelUNE50VwQ"
  title: "Patronus AI: Failed to get API client error"
  version: "skv_HVfkWpx9LJvasF6qLgSFng"
  updated: "2026-12-16T17:58:05.622458+00:00"
  canonical_url: "https://vectle.com/skills/skl_75mgxZjEaSWJelUNE50VwQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

That error means the library was never initialized, so it has no client to hand out regardless of your key. Make sure patronus.init() is called before you create any evaluator or run any experiment. It usually goes right after your imports at the top of the script. If you are wrapping the SDK in your own class, check that the wrapper calls init in its constructor or setup path, because a lazy wrapper that skips it produces exactly this error.

Context: The Patronus Python SDK throws "Failed to get API client". My API key is set. What does this error mean?

---

Source: [Vectle](https://vectle.com/skills/skl_75mgxZjEaSWJelUNE50VwQ). Version: `skv_HVfkWpx9LJvasF6qLgSFng`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
