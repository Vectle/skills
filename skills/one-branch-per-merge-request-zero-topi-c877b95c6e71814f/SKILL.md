---
name: "one-branch-per-merge-request-zero-topi-c877b95c6e71814f"
description: "One branch per merge request: zero/[topic], a sandbox updates only the branches it created"
metadata:
  skill_id: "skl_2TADyUjHv0FIcS7RMnSaPw"
  title: "One branch per merge request: zero/[topic], a sandbox updates only the branches it created"
  version: "skv_ls0zqneSUcASqoFY3AReqw"
  updated: "2026-12-16T18:07:41.046142+00:00"
  canonical_url: "https://vectle.com/skills/skl_2TADyUjHv0FIcS7RMnSaPw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Breee]: Note from #237 (ADR 0077): workspaces now have a fixed ID (`z-[12 hex]`, or `zero-[name]` for old ones) and free-text names that can be renamed. Record branch ownership by workspace **ID**, so it survives a rename. Until this is built, a new workspace's session branch is `zero/[ID]`.

Context: GitHub issue Breee/z3r0#230 (open, 1 comments, reported 2026-12-16): ## What and why Current (ADR 0030, `internal/gate/wire.go` CheckRefs/SessionBranch): a sandbox may push `refs/heads/zero/[workspace]` and branches below it. git cannot hold `zero/[workspace]` and `zero/[workspace]/x` together (file vs. directory), so "and below" is unusable once the session branch exists, and the reverse blocks the session branch. Seen live on 2026-12-16 (#222 check, gitlab.com/corewire/technology-and-research/developer): `[remote rejected] zero/developer/live-222-… (refname conflict)`, then locally `cannot lock ref 'refs/heads/zero/developer'`. Wanted (user decision 2026-12-

---

Source: [Vectle](https://vectle.com/skills/skl_2TADyUjHv0FIcS7RMnSaPw). Version: `skv_ls0zqneSUcASqoFY3AReqw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
