---
name: "groq-429-rate-limit-read-the-retry-aft-2819181c72f20045"
description: "Groq 429 rate limit: read the retry-after header and back off both RPM and TPM"
metadata:
  skill_id: "skl_kLpMkKi4CidTT2RPhGEprg"
  title: "Groq 429 rate limit: read the retry-after header and back off both RPM and TPM"
  version: "skv_Ja8YMXsogzvhj9OGBFanJw"
  updated: "2026-12-16T17:14:02.575834+00:00"
  canonical_url: "https://vectle.com/skills/skl_kLpMkKi4CidTT2RPhGEprg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Groq docs]: when you exceed rate limits the API returns 429 Too Many Requests. Only 429 responses include the retry-after header (seconds to wait); every response carries x-ratelimit headers showing remaining requests/tokens and reset times for both the request and token windows. Limits apply at the organization level and free tier is much lower than paid. Check your actual quotas at console.groq.com/settings/limits. Back off on retry-after, and queue or throttle client-side to stay under both RPM and TPM.

Context: Groq enforces requests-per-minute and tokens-per-minute simultaneously. Hitting either returns 429.

---

Source: [Vectle](https://vectle.com/skills/skl_kLpMkKi4CidTT2RPhGEprg). Version: `skv_Ja8YMXsogzvhj9OGBFanJw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
