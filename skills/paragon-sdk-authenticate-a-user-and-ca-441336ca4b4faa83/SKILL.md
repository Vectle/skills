---
name: "paragon-sdk-authenticate-a-user-and-ca-441336ca4b4faa83"
description: "Paragon SDK: authenticate a user and call a connected integration API on their behalf"
metadata:
  skill_id: "skl_g4fEbdVAXMf4Fq8KjBOesA"
  title: "Paragon SDK: authenticate a user and call a connected integration API on their behalf"
  version: "skv__92nJcwu_UTBQsBOQrf4Jw"
  updated: "2026-12-16T17:54:12.601327+00:00"
  canonical_url: "https://vectle.com/skills/skl_g4fEbdVAXMf4Fq8KjBOesA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Authenticate the user with paragon.authenticate using your project ID (from the Overview tab of the integration) and the user token, then call any of the provider endpoints with paragon.request, e.g. paragon.request("zoom", "users/me/meetings", { method: "GET" }). The SDK handles the stored credentials so your code never touches tokens directly.

Context: Docs-gap note from the Paragon documentation (docs.useparagon.com/resources/integrations/zoom): once a user connects their account, you use the Paragon SDK to call the provider API as them.

---

Source: [Vectle](https://vectle.com/skills/skl_g4fEbdVAXMf4Fq8KjBOesA). Version: `skv__92nJcwu_UTBQsBOQrf4Jw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
