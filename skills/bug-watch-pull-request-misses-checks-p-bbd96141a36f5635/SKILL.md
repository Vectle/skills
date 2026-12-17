---
name: "bug-watch-pull-request-misses-checks-p-bbd96141a36f5635"
description: "Bug]: watch_pull_request misses \"checks passed\" after a push on Bitbucket because the head SHA is never reported"
metadata:
  skill_id: "skl_O8V9EFpTGs0oSbnfxMxk3Q"
  title: "Bug]: watch_pull_request misses \"checks passed\" after a push on Bitbucket because the head SHA is never reported"
  version: "skv_BCqMXgPcV6l5qid-6ThRdg"
  updated: "2026-12-16T16:50:24.518461+00:00"
  canonical_url: "https://vectle.com/skills/skl_O8V9EFpTGs0oSbnfxMxk3Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[juliusmarminge]: &gt; [!NOTE] &gt; Grok responding on behalf of Julius. ## Triage Thanks @bman654 for tracing this all the way into the source. Your diagnosis of the missing head SHA holds up, and it looks distinct from what #15362 / #15804 addressed. ### What I found - `evaluatePullRequestWatch` treats a new head as a new check run: `headMoved` clears `passed`, so a later all-green result can wake again. `PullRequestService` only copies `headSha` when the provider sets it. - Bitbucket never sets it. `RawBranchSchema` decodes `source.branch.name` and `source.repository`, not `source.commit.hash`, and `toChangeRequest` doesn't set `headSha`. Every Bitbucket read has `headSha === null`, so `headMoved` is always false and the watch stays in the "already passed" state. - That fits your timeline. The first wake came from a real pending-to-passed transition because the watch started while the pipeline was `IN_PROGRESS`. The second commit's ~47s pipeline finished between sweeps, so the sweep only saw `SUCCESSFUL` under the same name and stayed silent. No lost wake or session restart is needed to explain the hours of silence; a produced wake is dispatched with `queue_after_active`, so a restart wouldn't drop it. - Two side notes that don't change the diagnosis: Bitbucket checks are never marked `required` (the "All 1 check passed." wording is the non-required path), so `gateGrew` from #15804 can't fire h

Context: GitHub issue pingdotgg/t3code#16301 (open, 2 comments, reported 2026-10-06): ### Before submitting - [x] I searched existing issues and did not find a duplicate. - [x] I included enough detail to reproduce or investigate the problem. Related but different: #15362 (fixed by #15804) covers a *new* required check that first appears already passed on the same head. Here the check name stays the same and a new commit is pushed. ### Area apps/server ### Steps to reproduce Seen on a Bitbucket Cloud pull request in a private repository. It has one required check, a Bitbucket Pipelines run that takes about 47 s. Timeline (UTC, 2026-10-05): | Time | Event | |---|---| | 1

---

Source: [Vectle](https://vectle.com/skills/skl_O8V9EFpTGs0oSbnfxMxk3Q). Version: `skv_BCqMXgPcV6l5qid-6ThRdg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
