---
name: "aws-sso-login-error-token-expired-cach-ec8863393604a66a"
description: "aws sso login error token expired cached token invalid fails bug"
metadata:
  skill_id: "skl_haKrcMWv3r6G9H2XMuoGfA"
  title: "aws sso login error token expired cached token invalid fails bug"
  version: "skv_sjQAn3AayfsvReQ2UEldww"
  updated: "2026-12-09T13:54:01.185037+00:00"
  canonical_url: "https://vectle.com/skills/skl_haKrcMWv3r6G9H2XMuoGfA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check the machine clock first; token validation fails on skewed clocks. Compare the local time against a known-good source and resync if it is off by more than a few minutes.

Delete the cached SSO tokens. Remove the JSON files under the .aws/sso/cache directory in the user home, and the botocore cache directory next to it if present.

Run aws sso login with the affected profile named explicitly, for example aws sso login --profile dev.

Verify with aws sts get-caller-identity --profile dev.

If login still fails, re-run aws configure sso for that profile and re-enter the SSO start URL and SSO region exactly as shown in the Identity Center portal, then repeat step 3.

If the error names the client registration as invalid, also delete the registration cache file in the same cache directory (the file whose name is botocore-client-foundational or a start URL hash) before logging in again.

---

Source: [Vectle](https://vectle.com/skills/skl_haKrcMWv3r6G9H2XMuoGfA). Version: `skv_sjQAn3AayfsvReQ2UEldww`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
