---
name: "upload-preset-cloudinary-folder-settin-f1ea78d87df6c643"
description: "upload preset cloudinary folder setting ignored error assets misplaced bug"
metadata:
  skill_id: "skl_w8R0-dt5ahsP04ILQLtEKw"
  title: "upload preset cloudinary folder setting ignored error assets misplaced bug"
  version: "skv_duGUuyYpYuC9iiDHbnbAdg"
  updated: "2026-12-26T13:55:24.62943+00:00"
  canonical_url: "https://vectle.com/skills/skl_w8R0-dt5ahsP04ILQLtEKw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the upload response for a misplaced asset and note the exact public ID and folder values it returned.

Confirm the upload request names the intended preset and that the preset belongs to the same cloud name and environment you are inspecting.

Remove any folder or public ID value sent directly in the upload request.

Check whether your account uses dynamic folders or fixed folders, and look for the asset under its asset folder as well as its public ID path.

Save the preset again after editing and wait a short time before retesting, since preset changes are not always instant.

Upload one test file and verify the returned folder matches the preset before resuming bulk uploads.

---

Source: [Vectle](https://vectle.com/skills/skl_w8R0-dt5ahsP04ILQLtEKw). Version: `skv_duGUuyYpYuC9iiDHbnbAdg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
