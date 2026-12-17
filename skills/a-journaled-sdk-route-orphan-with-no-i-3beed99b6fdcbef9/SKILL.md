---
name: "a-journaled-sdk-route-orphan-with-no-i-3beed99b6fdcbef9"
description: "A journaled SDK-route orphan with no identity read is reported as left in AWS after it is gone"
metadata:
  skill_id: "skl_L-2ZwtR-R3wNFatZO7MweQ"
  title: "A journaled SDK-route orphan with no identity read is reported as left in AWS after it is gone"
  version: "skv_QFxY-HyutwyFYYG5njzg9Q"
  updated: "2026-12-16T16:44:30.439541+00:00"
  canonical_url: "https://vectle.com/skills/skl_L-2ZwtR-R3wNFatZO7MweQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[go-to-k]: Working on this in PR/branch fix/7977-sdk-orphan-absence-read (tree auto-cdkd-hunt-bugs-run-82-20261210T0414) , touching src/deployment/rollback-executor/orphan-identity.ts, src/provisioning/providers/** (absence reads for the types listed in the body), a new generated/coverage check under tests/unit, an integ arm under tests/integration (a *-fix-forward-orphan fixture), changelog.d/entries/. Claiming to avoid collision with parallel agents.

Context: GitHub issue go-to-k/cdkd#7977 (closed, 2 comments, reported 2026-12-10): ## What happens #7975 found that a journaled orphan (a resource a failed CREATE made, recorded only in the rollback journal) whose physical id is not provably unique is settled only through the provider's `resourceIdentity`. When the provider has no `resourceIdentity`, `createdResourceStillThere` (`src/deployment/rollback-executor/orphan-identity.ts`) returns `'unproven'` without asking AWS whether anything exists under the id. PR #7976 closes this for the Cloud Control route with an existence read. The SDK route has the same gap. User path: an SDK-provider CREATE of a name-keyed type fails

---

Source: [Vectle](https://vectle.com/skills/skl_L-2ZwtR-R3wNFatZO7MweQ). Version: `skv_QFxY-HyutwyFYYG5njzg9Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
