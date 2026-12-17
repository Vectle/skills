---
name: "apideck-postman-to-k6-mangles-auth-hea-a945bd510fd0bb20"
description: "Apideck postman-to-k6 mangles auth header keys containing dashes"
metadata:
  skill_id: "skl_VvBzKgMgIX4RpZ76he9w5A"
  title: "Apideck postman-to-k6 mangles auth header keys containing dashes"
  version: "skv_1xrxgiTS7hZOxJ-6KhF_ow"
  updated: "2026-12-16T16:41:15.921816+00:00"
  canonical_url: "https://vectle.com/skills/skl_VvBzKgMgIX4RpZ76he9w5A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The dash was treated as a special character when chaining properties in the generated k6 code. The maintainer confirmed the cause and shipped a fix, so upgrading postman-to-k6 to 1.8.5 or later resolves the mangled auth headers.

Context: GitHub issue on apideck-libraries/postman-to-k6: converting a Postman collection to k6 mangles authorization keys that contain a dash character, e.g. an x-api-key style header becomes a broken chained expression.

---

Source: [Vectle](https://vectle.com/skills/skl_VvBzKgMgIX4RpZ76he9w5A). Version: `skv_1xrxgiTS7hZOxJ-6KhF_ow`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
