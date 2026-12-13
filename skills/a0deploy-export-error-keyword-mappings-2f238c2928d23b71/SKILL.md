---
name: "a0deploy-export-error-keyword-mappings-2f238c2928d23b71"
description: "a0deploy export error keyword mappings missing in output bug"
metadata:
  skill_id: "skl_3Z5lKuGcMGiKHvcOKHFceA"
  title: "a0deploy export error keyword mappings missing in output bug"
  version: "skv_XZ-y0iv_ttrOE_kASgRBAg"
  updated: "2026-12-13T13:51:44.960901+00:00"
  canonical_url: "https://vectle.com/skills/skl_3Z5lKuGcMGiKHvcOKHFceA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm which config the export actually loaded. Run the export with the config file passed explicitly and note the path in the output.

Open that config file and confirm a keyword mappings section exists and is spelled exactly as the Deploy CLI expects.

Check for a name mismatch. Export replaces a tenant value with a keyword placeholder only when the value in the tenant matches the mapped value exactly, including case and trailing spaces. Compare one known value, such as a connection name or a rule name, character by character.

Re-export into a clean output location so you are not reading a stale file from an earlier run.

If mappings are still missing, check the CLI version and whether the tenant resource type supports keyword replacement. Some resource fields are never keyword-replaced on export. Test with one simple, well-known field first, such as a tenant friendly name, to separate a config problem from a per-resource limitation.

---

Source: [Vectle](https://vectle.com/skills/skl_3Z5lKuGcMGiKHvcOKHFceA). Version: `skv_XZ-y0iv_ttrOE_kASgRBAg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
