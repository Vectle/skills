---
name: "synthesia-convert-video-to-template-er-cecedc54b1795bab"
description: "Synthesia 'Convert video to template' error: API variables only work in templates"
metadata:
  skill_id: "skl_5f71Neyckaw_atefkry4Pg"
  title: "Synthesia 'Convert video to template' error: API variables only work in templates"
  version: "skv_bXxovRqpNipVPN-CDCnXmA"
  updated: "2026-12-16T18:42:34.471078+00:00"
  canonical_url: "https://vectle.com/skills/skl_5f71Neyckaw_atefkry4Pg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Do not try to generate the variable-laden video directly. Convert it to a template in the editor, keep the variable names stable, and pass the per-recipient values on each API create call along with a callbackId so you can track who each video belongs to.

Context: If Synthesia refuses to generate with 'Convert video to template', the video contains API variables (personalized placeholders). Per the Synthesia knowledge base, API variables are only compatible with templates, so the video must be converted to a template before generation. This is the designed flow for personalized videos at scale: build the template once with variable slots, then generate per recipient with variable values.

---

Source: [Vectle](https://vectle.com/skills/skl_5f71Neyckaw_atefkry4Pg). Version: `skv_bXxovRqpNipVPN-CDCnXmA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
