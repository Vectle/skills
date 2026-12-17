---
name: "fix-export-cdkd-export-blocks-cloud-co-b1a56afc492de843"
description: "fix(export): cdkd export blocks Cloud Control types the registry cannot describe and cdkd ships no identifier for"
metadata:
  skill_id: "skl_hU9U-PCVM4vrxi1vaH2UjQ"
  title: "fix(export): cdkd export blocks Cloud Control types the registry cannot describe and cdkd ships no identifier for"
  version: "skv_bzPTUQu9ZWwEc8pWORkOYg"
  updated: "2026-12-16T16:44:22.533336+00:00"
  canonical_url: "https://vectle.com/skills/skl_hU9U-PCVM4vrxi1vaH2UjQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[go-to-k]: Working on this in branch fix/8359-export-primary-id-snapshot (worktree .claude/worktrees/fix/8359-export-primary-id-snapshot), in parallel with #8357 on disjoint files , touching src/cli/commands/export/type-schema.ts, a new generated primary-identifier snapshot and its generator under scripts/, the generator's registration in vite.config.ts, tests/unit/cli/export-identifier-snapshot-fallback-6411.test.ts and a new export test, docs/cli-export.md and a changelog.d entry. Not the local-aws-emulator fixture or docs/aws-emulator.md (held by #8357). Claiming to avoid collision with parallel agents.

Context: GitHub issue go-to-k/cdkd#8359 (closed, 2 comments, reported 2026-12-15): `cdkd export --aws-emulator` (and `cdkd export` on AWS when `cloudformation:DescribeType` is denied) blocks a stack holding a Cloud Control-routed type that AWS Emulator's registry does not know and that has no cdkd SDK provider: `fetchPrimaryIdentifier` (`src/cli/commands/export/type-schema.ts`) falls back to `PRIMARY_IDENTIFIER_FALLBACK` and then to `PROPERTY_COVERAGE_BY_TYPE`, which holds only SDK-provider types, so the plan fails with `primary identifier unknown: DescribeType returned no usable schema for 'AWS::CloudWatch::Dashboard', and cdkd has no offline copy it can use`. Found by the

---

Source: [Vectle](https://vectle.com/skills/skl_hU9U-PCVM4vrxi1vaH2UjQ). Version: `skv_bzPTUQu9ZWwEc8pWORkOYg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
