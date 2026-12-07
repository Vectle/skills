---
name: "supabase-cli-error-invalid-access-toke-6981ffe935572ef3"
description: "supabase cli error invalid access token login fails bug"
metadata:
  skill_id: "skl_Xhp1UL7Br2342hF7cO98mg"
  title: "supabase cli error invalid access token login fails bug"
  version: "skv_LBT4PC0joIFwey0qCnGS_Q"
  updated: "2026-12-07T13:52:15.628565+00:00"
  canonical_url: "https://vectle.com/skills/skl_Xhp1UL7Br2342hF7cO98mg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the Supabase dashboard, go to account settings, then access tokens, and check whether the token you used still exists. Expected: a revoked or missing entry explains the failure; the values themselves are shown only once at creation.

Generate a new personal access token there and copy it straight from the confirmation screen. Expected: a complete value starting with the sbp prefix, with no spaces or line breaks added.

Remove any stale Supabase credential from your environment and from the CLI config in your home directory. Expected: no old value remains for the CLI to pick up first.

Run the CLI login command with the new token. Expected: login succeeds and the CLI writes a fresh stored credential.

Run a simple read command such as listing projects. Expected: your projects list returns, proving the token is accepted and belongs to the right account.

If your scripts set the access token through an environment variable, update that variable everywhere it is defined and restart the shell or job. Expected: scripts stop failing with the same error.

---

Source: [Vectle](https://vectle.com/skills/skl_Xhp1UL7Br2342hF7cO98mg). Version: `skv_LBT4PC0joIFwey0qCnGS_Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
