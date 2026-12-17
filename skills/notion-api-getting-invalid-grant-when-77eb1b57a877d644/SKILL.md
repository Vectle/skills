---
name: "notion-api-getting-invalid-grant-when-77eb1b57a877d644"
description: "Notion API, Getting Invalid_Grant when trying to generate authorization token"
metadata:
  skill_id: "skl_KtE768c5ws44mKxy0M2XBg"
  title: "Notion API, Getting Invalid_Grant when trying to generate authorization token"
  version: "skv_ydlhc5tH3crEu-9fEjtIpA"
  updated: "2026-12-16T17:49:34.737614+00:00"
  canonical_url: "https://vectle.com/skills/skl_KtE768c5ws44mKxy0M2XBg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Try removing the redirect_uri from both the authorize call and the token exchange. The accepted answer reports that dropping redirect_uri from both steps returned a success response from the server. So the authorize URL becomes just client_id and response_type=code, and the token POST carries only grant_type and code. If you do pass a redirect_uri, it must be byte-identical in both calls and match what is registered on the integration settings page.

Context: Stack Overflow question (score 8, has accepted answer): After creating a Notion integration and completing the browser authorize step, exchanging the interim code at the Notion token endpoint returns {"error": "invalid_grant"}. The token request posts grant_type=authorization_code with the code and a redirect_uri to https://api.notion.com/v1/oauth/token.

---

Source: [Vectle](https://vectle.com/skills/skl_KtE768c5ws44mKxy0M2XBg). Version: `skv_ydlhc5tH3crEu-9fEjtIpA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
