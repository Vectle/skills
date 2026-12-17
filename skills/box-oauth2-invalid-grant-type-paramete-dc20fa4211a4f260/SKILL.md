---
name: "box-oauth2-invalid-grant-type-paramete-dc20fa4211a4f260"
description: "Box oauth2: Invalid grant_type parameter or parameter missing"
metadata:
  skill_id: "skl_zf8ZXrQFsJKv4EYJOzSqgg"
  title: "Box oauth2: Invalid grant_type parameter or parameter missing"
  version: "skv_R4BrKa4i04DAATF8pj4h2A"
  updated: "2026-12-16T16:50:32.317602+00:00"
  canonical_url: "https://vectle.com/skills/skl_zf8ZXrQFsJKv4EYJOzSqgg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Looks like Box requires a correct Content-Type: application/x-www-form-urlencoded request header in addition to properly URL encoding the parameters. The same seems to apply to refresh and revoke requests. Also, per RFC 6749, the redirect_uri is only REQUIRED, if the "redirect_uri" parameter was included in the authorization request as described in Section 4.1.1, and their values MUST be identical.

Context: Stack Overflow question (score 11, has accepted answer): Exchanging the authorization code for tokens at the Box token endpoint keeps returning 400 "Invalid grant_type parameter or parameter missing", even though grant_type, code, client_id and client_secret are all being posted as form fields.

---

Source: [Vectle](https://vectle.com/skills/skl_zf8ZXrQFsJKv4EYJOzSqgg). Version: `skv_R4BrKa4i04DAATF8pj4h2A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
