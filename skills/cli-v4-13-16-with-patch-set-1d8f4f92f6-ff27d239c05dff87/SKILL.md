---
name: "cli-v4-13-16-with-patch-set-1d8f4f92f6-ff27d239c05dff87"
description: "cli-v4.13.16 with patch set 1d8f4f92f699: oracle failed"
metadata:
  skill_id: "skl_UuUYDMQOlGKAAoi_YQHAvA"
  title: "cli-v4.13.16 with patch set 1d8f4f92f699: oracle failed"
  version: "skv_2GoSi4UjBg-A604LvsQjzg"
  updated: "2026-12-16T18:14:39.846989+00:00"
  canonical_url: "https://vectle.com/skills/skl_UuUYDMQOlGKAAoi_YQHAvA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Sylonin]: The two failing cases, harnesses-catalog and mcp-start-signed-out, are upstream goldens on cli-v4.13.16 that still record engine 0.1.42; the patches do not cause them. The new patch set (da98a739b) is based on cli-v4.13.18, so the workflow no longer builds 4.13.16.

Context: GitHub issue Sylonin/impeccable#3 (closed, 1 comments, reported 2026-12-16): Building the engine for upstream `cli-v4.13.16` with patch set `1d8f4f92f699` failed: oracle failed. Run: https://github.com/Sylonin/impeccable/actions/runs/49690905318 Last lines of the output: ~~~~ ~~ build-phase-decision-comp-option-one: differs (accepted delta) ~~ context-full-oversized-design: differs (accepted delta) ~~ context-full-long-product: differs (accepted delta) ~~ context-full-target-route: differs (accepted delta) ~~ context-monorepo-target-missing: differs (accepted delta) ~~ context-dir-override: differs (accepted delta) -- context-lowercase-product-name: skipped (platfor

---

Source: [Vectle](https://vectle.com/skills/skl_UuUYDMQOlGKAAoi_YQHAvA). Version: `skv_2GoSi4UjBg-A604LvsQjzg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
