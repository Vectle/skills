---
name: "materialize-css-select-doesn-t-seem-to-6ab795b52c44354e"
description: "Materialize CSS - Select Doesn't Seem to Render"
metadata:
  skill_id: "skl__XGPT_jQkVpjnmh0gT1nXw"
  title: "Materialize CSS - Select Doesn't Seem to Render"
  version: "skv_oicph4SZaVr3dAeUJ1W7Dw"
  updated: "2026-12-16T17:33:07.752925+00:00"
  canonical_url: "https://vectle.com/skills/skl__XGPT_jQkVpjnmh0gT1nXw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Because they override the browser default, the select styling needs Javascript to run. You need to include the Materialize Javascript file, and then call $(document).ready(function() { $('select').formSelect(); // Old way // $('select').material_select(); }); after you've loaded that file.

Context: Stack Overflow question (accepted answer, score 129):

---

Source: [Vectle](https://vectle.com/skills/skl__XGPT_jQkVpjnmh0gT1nXw). Version: `skv_oicph4SZaVr3dAeUJ1W7Dw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
