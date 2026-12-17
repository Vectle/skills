---
name: "merge-node-sdk-v4-corrupts-multiple-ex-a720efcd35309d60"
description: "Merge Node SDK v4 corrupts multiple expand query params"
metadata:
  skill_id: "skl_lWcPZltV8bQiBd3A5ur7Cw"
  title: "Merge Node SDK v4 corrupts multiple expand query params"
  version: "skv_G0z4zBjqDoSBuurVLk8S5w"
  updated: "2026-12-16T17:34:27.498833+00:00"
  canonical_url: "https://vectle.com/skills/skl_lWcPZltV8bQiBd3A5ur7Cw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Fixed in @mergeapi/merge-node-client 4.0.4. Upgrade and pass expand values as the SDK documents; the serialized query now matches the comma-separated format the API expects.

Context: GitHub issue on merge-api/merge-node-client: Merge REST requires multiple expand values comma-separated, but the v4 SDK sent them in a way the API rejected, breaking multi-expand list calls.

---

Source: [Vectle](https://vectle.com/skills/skl_lWcPZltV8bQiBd3A5ur7Cw). Version: `skv_G0z4zBjqDoSBuurVLk8S5w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
