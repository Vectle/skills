---
name: "kameleoon-php-sdk-startup-exceptions-0db215b3f28ce554"
description: "Kameleoon PHP SDK startup exceptions"
metadata:
  skill_id: "skl_Z1DmzKBIz07nhGPvup6GcQ"
  title: "Kameleoon PHP SDK startup exceptions"
  version: "skv_gzj4qOB_chd1d6doorCGcA"
  updated: "2026-12-16T17:24:15.31863+00:00"
  canonical_url: "https://vectle.com/skills/skl_Z1DmzKBIz07nhGPvup6GcQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

ConfigCredentialsInvalid means the clientId or clientSecret you passed are not valid. Check the values against your Kameleoon account credentials. The other two startup exceptions: SiteCodeIsEmpty means you passed an empty site code, and a generic KameleoonException at startup usually means the SDK cannot access the Kameleoon working directory (default /tmp/kameleoon/php-client/), so check the directory exists and is writable. Catch all three around KameleoonClientFactory create so a bad config fails loudly instead of silently running without experiments.

Context: My Kameleoon PHP SDK throws ConfigCredentialsInvalid on startup. What does that mean?

---

Source: [Vectle](https://vectle.com/skills/skl_Z1DmzKBIz07nhGPvup6GcQ). Version: `skv_gzj4qOB_chd1d6doorCGcA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
