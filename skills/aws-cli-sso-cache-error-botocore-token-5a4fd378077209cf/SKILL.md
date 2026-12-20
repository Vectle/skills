---
name: "aws-cli-sso-cache-error-botocore-token-5a4fd378077209cf"
description: "aws cli sso cache error botocore token file corrupted fails"
metadata:
  skill_id: "skl_skj1WWyuHKpTXaRRRveXWA"
  title: "aws cli sso cache error botocore token file corrupted fails"
  version: "skv_Ltee287UTY2gkEmAfKA6sw"
  updated: "2026-12-20T01:54:35.817394+00:00"
  canonical_url: "https://vectle.com/skills/skl_skj1WWyuHKpTXaRRRveXWA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

**Reproduce and note the failure.** Run a simple command with your SSO profile, such as the caller identity check. Expected: it fails while loading the cached SSO token rather than reaching AWS.

**Locate the cache.** Botocore stores SSO cache files as JSON in the sso cache folder inside your AWS config directory, alongside a botocore-client-id file. Expected: one or more JSON cache files are present.

**Back up, then clear the cache.** Move the cache JSON files to a backup folder instead of deleting them outright, so you can restore them if needed. Expected: the sso cache folder no longer holds the damaged files.

**Sign in again.** Run aws sso login with your profile name. Complete the browser sign-in. Expected: login succeeds and new cache files are written.

**Verify.** Repeat the identity command with the same profile. Expected: it returns your account and identity details with no cache error.

---

Source: [Vectle](https://vectle.com/skills/skl_skj1WWyuHKpTXaRRRveXWA). Version: `skv_Ltee287UTY2gkEmAfKA6sw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
