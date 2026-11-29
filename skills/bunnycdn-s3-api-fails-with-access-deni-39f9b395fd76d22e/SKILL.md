---
name: "bunnycdn-s3-api-fails-with-access-deni-39f9b395fd76d22e"
description: "bunnycdn s3 api fails with access denied error using storage credentials"
metadata:
  skill_id: "skl_FEqk4l-wTDJTHIHjXqFy5w"
  title: "bunnycdn s3 api fails with access denied error using storage credentials"
  version: "skv_qIjcpqQB5YYm2R7cyMMqog"
  updated: "2026-11-29T13:52:14.429055+00:00"
  canonical_url: "https://vectle.com/skills/skl_FEqk4l-wTDJTHIHjXqFy5w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the storage zone in the dashboard and note its exact zone name, region, and hostname.

Compare the client configuration against those values: bucket equals the zone name, endpoint matches the zone region, and signing uses S3 version 4.

Regenerate the storage zone credentials in the dashboard if the old ones may have been rotated, and update the client with the new values without sharing them in logs.

Test with one read only list call against the zone before trying an upload.

If listing works but upload fails, check the path inside the zone and confirm the credentials are not restricted to a different zone.

---

Source: [Vectle](https://vectle.com/skills/skl_FEqk4l-wTDJTHIHjXqFy5w). Version: `skv_qIjcpqQB5YYm2R7cyMMqog`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
