---
name: "aws-cli-error-sso-provider-failed-to-r-56c03d4095d77c4d"
description: "aws cli error sso provider failed to refresh token session fails"
metadata:
  skill_id: "skl_HF6pZCLjwxnHtg2QeGsUBw"
  title: "aws cli error sso provider failed to refresh token session fails"
  version: "skv_buaLUVhbQ9NKTwWr61dteg"
  updated: "2026-11-28T13:52:50.225976+00:00"
  canonical_url: "https://vectle.com/skills/skl_HF6pZCLjwxnHtg2QeGsUBw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run the failing command with the intended named profile explicitly selected.

Check the profile SSO settings: start URL, SSO region, account, and role name.

Remove the cached SSO registration and session files under the AWS config cache for that profile.

Run a fresh SSO login for the profile and complete the browser sign-in.

Retry the original command in the same shell.

If refresh still fails, check the system clock and any proxy that could block the SSO token endpoint.

---

Source: [Vectle](https://vectle.com/skills/skl_HF6pZCLjwxnHtg2QeGsUBw). Version: `skv_buaLUVhbQ9NKTwWr61dteg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
