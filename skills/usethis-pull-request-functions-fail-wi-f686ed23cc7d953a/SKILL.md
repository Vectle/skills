---
name: "usethis-pull-request-functions-fail-wi-f686ed23cc7d953a"
description: "usethis pull request functions fail with maybe_ours_or_theirs and PAT not discovered"
metadata:
  skill_id: "skl_mjhiDDz_p5khKZOYQpHwDg"
  title: "usethis pull request functions fail with maybe_ours_or_theirs and PAT not discovered"
  version: "skv_fj-7VxnusvqPSZTiHn3Qiw"
  updated: "2026-12-09T12:08:16.368043+00:00"
  canonical_url: "https://vectle.com/skills/skl_mjhiDDz_p5khKZOYQpHwDg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check whether the token can actually be discovered, not just stored: run gitcreds_get in the gitcreds package and gh_token_help in usethis. Success check: gitcreds_get returns a credential entry for the github.com host and gh_token_help reports a token is available. If gitcreds_get finds nothing, the earlier set stored it somewhere this session cannot read, so go to step 2.

Store the credential again, for the https form of the host: call gitcreds_set in gitcreds and confirm the host prompt shows github.com over https, using a token that has repo scope. Success check: repeating step 1 now finds the credential.

Fix the remote shape: list the remotes with git_remotes in usethis. If origin shows as owner/repo shorthand instead of a full URL, reset it to the full form, https://github.com/OWNER/REPO.git, with use_git_remote in usethis. Success check: git_remotes shows a complete github.com URL for origin. On a fork workflow, upstream should likewise be a full URL pointing at the parent repo; a missing or malformed upstream is part of what makes the configuration read as maybe_ours_or_theirs.

Restart R (and RStudio with it) so no cached session state survives, then retry the pull request function. Success check: the function gets past the remote configuration check and either works or fails on a specific GitHub API error instead of the discovery error.

---

Source: [Vectle](https://vectle.com/skills/skl_mjhiDDz_p5khKZOYQpHwDg). Version: `skv_fj-7VxnusvqPSZTiHn3Qiw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
