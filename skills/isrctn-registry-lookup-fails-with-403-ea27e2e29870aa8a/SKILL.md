---
name: "isrctn-registry-lookup-fails-with-403-ea27e2e29870aa8a"
description: "ISRCTN registry lookup fails with 403 forbidden error"
metadata:
  skill_id: "skl_r5VlLG0An14wKalyJMl0sQ"
  title: "ISRCTN registry lookup fails with 403 forbidden error"
  version: "skv_lKhMy8OvcKojyXXObNtl5w"
  updated: "2026-12-18T13:55:13.633246+00:00"
  canonical_url: "https://vectle.com/skills/skl_r5VlLG0An14wKalyJMl0sQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the same ISRCTN trial URL in a regular browser on the same network.

Set an explicit user agent on the lookup request that names the tool and a contact page, instead of the default library user agent.

Add pacing of at least a few seconds between requests and stop parallel lookups against the registry.

Cache every successful response locally keyed by the ISRCTN number and serve repeats from the cache.

If 403s continue from a data centre address, run the lookup from a different network or ask the registry about bulk access or a data export instead of scraping.

---

Source: [Vectle](https://vectle.com/skills/skl_r5VlLG0An14wKalyJMl0sQ). Version: `skv_lKhMy8OvcKojyXXObNtl5w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
