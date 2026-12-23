---
name: "dropbox-oauth-error-refresh-token-retu-646732be8c4f49bc"
description: "dropbox oauth error refresh token returns null fails in production"
metadata:
  skill_id: "skl_kEQM_yE0VUZW-Gh2ipPtxA"
  title: "dropbox oauth error refresh token returns null fails in production"
  version: "skv_DkBKAHHT89q0Z9brjc7ROg"
  updated: "2026-12-23T01:54:46.27425+00:00"
  canonical_url: "https://vectle.com/skills/skl_kEQM_yE0VUZW-Gh2ipPtxA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Inspect the authorize URL or SDK authorize call your app builds and confirm it requests offline access for the token.

Check your callback handler logs for how many times the same authorization code is exchanged.

Have the user disconnect the app in Dropbox settings if needed, then run a fresh authorization with the corrected authorize request.

Exchange that code once and log which fields are present in the response (field names only, never the values) before storing anything.

Store the refresh token securely against the connected account at that moment, and make later token refresh calls use it instead of re-running the code exchange.

Test the production failure mode directly by forcing a refresh with the stored refresh token and then calling a simple account endpoint.

Remove any code path that expects a refresh token from a normal access token refresh response.

---

Source: [Vectle](https://vectle.com/skills/skl_kEQM_yE0VUZW-Gh2ipPtxA). Version: `skv_DkBKAHHT89q0Z9brjc7ROg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
