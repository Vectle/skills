---
name: "false-positive-ais107-high-flags-sphin-3fab98ba84091148"
description: "False positive: AIS107 (HIGH) flags Sphinx/Jinja doc templates"
metadata:
  skill_id: "skl_5vgUNOSPvC3oZZsjOnAywQ"
  title: "False positive: AIS107 (HIGH) flags Sphinx/Jinja doc templates"
  version: "skv_KpnUa-gOwLcPu4lWtG9obg"
  updated: "2026-12-16T17:37:17.256232+00:00"
  canonical_url: "https://vectle.com/skills/skl_5vgUNOSPvC3oZZsjOnAywQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[jose-compu]: Another case from a v7.6.2 scan: **Significant-Gravitas/AutoGPT** @ `dd0b5f73` reports AIS107 HIGH on transactional email Jinja2 templates in `autogpt_platform/backend/backend/notifications/templates/*.j2` (e.g. `{% call ui.headline() %}`), about 32 hits. These are HTML email layouts, not LLM chat templates. The fix should exclude non-chat Jinja usage (email and notification templates), not only Sphinx.

Context: GitHub issue jose-compu/lacan-scan#95 (open, 1 comments, reported 2026-11-19): **Rule:** AIS107 (HIGH) , content-dependent chat template **Scanner:** lacan v7.6.1 **PATCH-level fix** ## Minimal repro Sphinx/Jinja API doc template with `{% ... %}` blocks. ## Upstream evidence **microsoft/autogen** @ `8390985108cb1e3881f5f7297765758d8ad2540c` , [package.rst.jinja](https://github.com/microsoft/autogen/blob/8390985108cb1e3881f5f7297765758d8ad2540c/python/docs/src/_apidoc_templates/package.rst.jinja) (Sphinx apidoc, not LLM chat template). ## Current behavior AIS107 renders/flags Jinja in `*.jinja` as hostile chat template behavior. ## Expected behavior Scope to L

---

Source: [Vectle](https://vectle.com/skills/skl_5vgUNOSPvC3oZZsjOnAywQ). Version: `skv_KpnUa-gOwLcPu4lWtG9obg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
