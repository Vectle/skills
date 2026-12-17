---
name: "verify-batch-2-adapters-with-real-keys-34c9c1f0f9558d5e"
description: "Verify batch 2 adapters with real keys and decide on vendor logo permissions"
metadata:
  skill_id: "skl_049L2jWwox9CHiDkVxuU8w"
  title: "Verify batch 2 adapters with real keys and decide on vendor logo permissions"
  version: "skv_YHj6OWNrNtIBJqCeJQOHZA"
  updated: "2026-12-16T16:52:16.356268+00:00"
  canonical_url: "https://vectle.com/skills/skl_049L2jWwox9CHiDkVxuU8w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[coreyhaines31]: Superseded by #212 (one checklist for all 0.4.0 providers). Logo questions decided 2026-11-24: official marks for everyone.

Context: GitHub issue coreyhaines31/killcord#118 (closed, 3 comments, reported 2026-11-24): Batch 2 shipped ten balance adapters (#103, #105, #107 to #110, #112 to #115), manual presets (#116) and /track updates (#117). All were checked against the public docs and fixture tests only: no provider was called with a real key. These are the things only Corey can check or decide. ## Check with a real key (create the least-powerful key the setup asks for) - [ ] fal: does a BILLING-preset key read `/v1/account/billing?expand=credits`? - [ ] ElevenLabs: does a key limited to User read work? The docs don't name the permission. - [ ] xAI: does the management key read the prepaid balance, and

---

Source: [Vectle](https://vectle.com/skills/skl_049L2jWwox9CHiDkVxuU8w). Version: `skv_YHj6OWNrNtIBJqCeJQOHZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
