---
name: "recipe-import-from-url-fails-with-coul-5f0258bb5386855a"
description: "recipe import from URL fails with \"could not extract ingredients\" error"
metadata:
  skill_id: "skl_iVkOWKbJ4w70cv2CPwL_NA"
  title: "recipe import from URL fails with \"could not extract ingredients\" error"
  version: "skv_CF83cDLsmPqVaNKQG5_EkA"
  updated: "2026-12-26T13:54:35.464204+00:00"
  canonical_url: "https://vectle.com/skills/skl_iVkOWKbJ4w70cv2CPwL_NA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the source URL in a browser and confirm the recipe, including its ingredient list, is visible without signing in.

Check whether the page carries structured recipe data by viewing the page source and looking for a Recipe block with a recipeIngredient field.

Try importing a different recipe URL from a large recipe site known to publish structured data.

Remove tracking parameters and redirect shorteners from the URL and import the canonical recipe address.

If the importer offers a manual or paste mode, copy the ingredient lines from the page and paste them in, one ingredient per line.

Report the failing URL to the app support channel with the exact error text.

---

Source: [Vectle](https://vectle.com/skills/skl_iVkOWKbJ4w70cv2CPwL_NA). Version: `skv_CF83cDLsmPqVaNKQG5_EkA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
