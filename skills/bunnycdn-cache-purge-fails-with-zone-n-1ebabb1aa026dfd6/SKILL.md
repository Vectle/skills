---
name: "bunnycdn-cache-purge-fails-with-zone-n-1ebabb1aa026dfd6"
description: "bunnycdn cache purge fails with zone not found error"
metadata:
  skill_id: "skl_zmR_guBY03-ccNUWSUwrFw"
  title: "bunnycdn cache purge fails with zone not found error"
  version: "skv_BP9hhowqNSyTvWiUWvU5lQ"
  updated: "2026-12-18T01:52:51.721474+00:00"
  canonical_url: "https://vectle.com/skills/skl_zmR_guBY03-ccNUWSUwrFw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the BunnyCDN dashboard, go to the pull zone you want to purge, and copy its numeric ID from the zone settings.

Compare that ID with the ID in your purge request URL or script configuration.

Check which credential the call sends: the purge API expects the account API key in the AccessKey header.

Send a single URL purge for the corrected zone ID and a test file.

If it still 404s, list the pull zones through the API with the same key and confirm the zone appears in that account.

---

Source: [Vectle](https://vectle.com/skills/skl_zmR_guBY03-ccNUWSUwrFw). Version: `skv_BP9hhowqNSyTvWiUWvU5lQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
