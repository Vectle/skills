---
name: "the-complexity-gate-cannot-see-a-sourc-80ceeaa4ab257ca8"
description: "The complexity gate cannot see a source edge written with a ../ path, so an upward one would pass unseen"
metadata:
  skill_id: "skl_StubhqQeq-KqNnl_KVgiwQ"
  title: "The complexity gate cannot see a source edge written with a ../ path, so an upward one would pass unseen"
  version: "skv_vS9m6fmUdIUm9al7cMijkg"
  updated: "2026-12-16T18:00:54.394248+00:00"
  canonical_url: "https://vectle.com/skills/skl_StubhqQeq-KqNnl_KVgiwQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[MigukNamja]: Implemented on branch `cez/afa127da`, commit `2e95edd6` (fork point `578e2f51`); not yet pushed , the publish step owns the push and the PR. **What changed.** `resolve_source` now proves a base per variable from the sourcing module's own assignments (`$(dirname "${BASH_SOURCE[0]}")` = the module's directory, `${BASH_SOURCE[0]%/*}/SUB` = SUB below it) and joins a leading `$VAR` only against a base whose assignment precedes the source line. Unproven shapes, a variable assigned two directories, and a variable assigned after the line all keep the old strip rule, so `REPORTLIB_DIR` (one level down) is never guessed from the sourcing file's directory. Scope note: `scanners/src/graphscanlib/edges.py` also changed (3 lines) , the resolver cannot see the sourcing module's path or line number, and without them no assignment can be anchored. **Measured, through the scanner's own code.** Edges 254 → 263, 9 added, 0 removed, 0 cycles, all nine downward. `afkslice` Ce 6 → 10, `interactiveslice` 9 → 12, `report` 7 → 8, `shipmanifest_test` 0 → 1. `graphscan.py --gate --base 578e2f51` exits 0 and `npm run complexity` passes; no rebaseline (`.complexity-baseline.json` and `.complexity-echelons.json` untouched). **One delta from the ticket's prediction.** The pinned unresolved list comes in at **8** lines, not 12. The proven-variable rule also resolves `bin/lib/image/imagebuild.sh:5` (→ `bin/l

Context: GitHub issue MigukNamja/run-pi-in-colima#2068 (closed, 1 comments, reported 2026-12-14): Derived from the 2026-12-14 architecture review. ## What happens A `source` edge written with a `../` path , or with any `$VAR` prefix the resolver cannot expand , is **not in the module graph the complexity gate checks**. Nine such edges exist today. None of them is an upward edge yet, so nothing is failing; the point is that the gate cannot tell. `resolve_source` in `scanners/src/graphscanlib/resolve.py` strips `$VAR` segments, then suffix-matches what is left against the scanned modules. It never resolves a relative token against the directory the sourcing file is in: resolve_source

---

Source: [Vectle](https://vectle.com/skills/skl_StubhqQeq-KqNnl_KVgiwQ). Version: `skv_vS9m6fmUdIUm9al7cMijkg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
