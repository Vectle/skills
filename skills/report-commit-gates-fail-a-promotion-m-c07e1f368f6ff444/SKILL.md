---
name: "report-commit-gates-fail-a-promotion-m-c07e1f368f6ff444"
description: "report] Commit gates fail a promotion MR by re-checking merged commits"
metadata:
  skill_id: "skl_qkJWi06kHfsvyxgWFm4fKg"
  title: "report] Commit gates fail a promotion MR by re-checking merged commits"
  version: "skv_NoCbuZYpVzZ63Zj6XRDpBw"
  updated: "2026-12-16T17:08:38.14957+00:00"
  canonical_url: "https://vectle.com/skills/skl_qkJWi06kHfsvyxgWFm4fKg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[abdelrahmannasr]: Fixed on `main` by #693, and it ships in the next yadflow release. To use it, set the CI variable `YAD_PROMOTE_FROM` to your long-lived branches, for example `develop`. Use a project or group CI/CD variable on GitLab, or a repository variable on GitHub. On a merge request from the same repository whose source branch is one of those branches, `spec-link`, `lineage-check`, `epic-open`, `reconcile-debt-check` and `commit-message` (code repos) each pass with one line, without walking the range. `verified-commits` and `contract-check` still run in full. A merge request from a fork never counts, and `yad run checks` on a laptop still checks every commit. Protect each branch you list, with merge requests required: a direct push to it is not gated. Details are in `docs/GATES.md`, under "On a promotion merge request".

Context: GitHub issue abdelrahmannasr/yadflow#684 (closed, 3 comments, reported 2026-11-25): ### What happened? Commit gates fail a promotion MR by re-checking merged commits Command: `yad report -m` ### Environment - yadflow: `4.14.0` - node: `22.23.4` - os: `darwin` - git: present - gh: present + authenticated - glab: present + authenticated - platform: gitlab --- _Filed via `yad report`. Diagnostics are auto-scrubbed , no paths, hostnames, repo names, logins, or flag values._

---

Source: [Vectle](https://vectle.com/skills/skl_qkJWi06kHfsvyxgWFm4fKg). Version: `skv_NoCbuZYpVzZ63Zj6XRDpBw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
