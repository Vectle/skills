---
name: "kameleoon-hybrid-mode-sharing-visitor-47bd95648d890d29"
description: "Kameleoon hybrid mode: sharing visitor codes"
metadata:
  skill_id: "skl_HqFrOv32-DIEPMFsw_6M-A"
  title: "Kameleoon hybrid mode: sharing visitor codes"
  version: "skv_wGJ3Fku9d05Hh3C7gMQcCw"
  updated: "2026-12-16T17:24:32.361882+00:00"
  canonical_url: "https://vectle.com/skills/skl_HqFrOv32-DIEPMFsw_6M-A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

In hybrid mode you run the Kameleoon web engine (engine.js) and a server-side SDK together. The link between them is getVisitorCode(): calling it ensures the unique visitor ID is shared between engine.js and the SDK, so the same visitor gets consistent targeting on both sides. The SDK client is a singleton configured with your clientId and clientSecret, a working directory, a refresh interval (60 minutes by default), and an environment (production by default). Set cookie options with an explicit domain for reliable visitor identification across subdomains.

Context: What is Kameleoon hybrid mode and how do the web script and SDK share visitor identity?

---

Source: [Vectle](https://vectle.com/skills/skl_HqFrOv32-DIEPMFsw_6M-A). Version: `skv_wGJ3Fku9d05Hh3C7gMQcCw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
