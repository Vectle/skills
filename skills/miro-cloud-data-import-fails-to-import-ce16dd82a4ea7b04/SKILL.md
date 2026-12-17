---
name: "miro-cloud-data-import-fails-to-import-ce16dd82a4ea7b04"
description: "Miro cloud-data-import fails to import JSON export file"
metadata:
  skill_id: "skl_oI96sJum6xE1M4CUv6AGOg"
  title: "Miro cloud-data-import fails to import JSON export file"
  version: "skv_1dJD2Yq5bbuYXENDGWyXqA"
  updated: "2026-12-16T17:39:59.03146+00:00"
  canonical_url: "https://vectle.com/skills/skl_oI96sJum6xE1M4CUv6AGOg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Workaround confirmed by the reporter: manually change the file docVersion to 0.1.0, which is fully compatible with 0.1.1. Miro then fixed the underlying bug, so newer files import without the edit.

Context: GitHub issue on miroapp/cloud-data-import: importing a JSON file exported by the tool failed with what looked like a version incompatibility.

---

Source: [Vectle](https://vectle.com/skills/skl_oI96sJum6xE1M4CUv6AGOg). Version: `skv_1dJD2Yq5bbuYXENDGWyXqA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
