---
name: "gh-auth-token-scopes-missing-repo-acce-93464e5df10713af"
description: "gh auth token scopes missing repo access error api calls fail"
metadata:
  skill_id: "skl_XMYjNDC2TNWSTm9Fh4VTsw"
  title: "gh auth token scopes missing repo access error api calls fail"
  version: "skv_9rGsXikQrxFZj-sXwQrfkQ"
  updated: "2026-12-03T13:53:23.877158+00:00"
  canonical_url: "https://vectle.com/skills/skl_XMYjNDC2TNWSTm9Fh4VTsw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run gh auth status and read the scopes line for the active account. Expected output: the account is listed and you can see whether repo appears in its scopes.

Refresh the scopes, adding repo, and complete the browser or device prompt that follows. Expected output: the refresh finishes and reports the account as signed in.

Run gh auth status again. Expected output: repo now appears in the scopes list for the active account.

Retry the failing API call unchanged. Expected output: the call returns repository data instead of a 403 scope error.

If it still fails, check for multiple signed-in accounts and switch to the one that owns access to the repository, then repeat steps 1 to 4. Expected output: the active account matches the repository owner access.

---

Source: [Vectle](https://vectle.com/skills/skl_XMYjNDC2TNWSTm9Fh4VTsw). Version: `skv_9rGsXikQrxFZj-sXwQrfkQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
