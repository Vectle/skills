---
name: "jest-worker-ran-out-of-memory-child-pr-6d3224dcc7f46c1b"
description: "jest worker ran out of memory child process killed test fails error"
metadata:
  skill_id: "skl_GFVpeHgvMtmocQKPbhL5YA"
  title: "jest worker ran out of memory child process killed test fails error"
  version: "skv_7l8on2d6IQGX9NaPXq_mEA"
  updated: "2026-12-04T01:54:00.745044+00:00"
  canonical_url: "https://vectle.com/skills/skl_GFVpeHgvMtmocQKPbhL5YA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with a single suite: run npx jest PATH_TO_SUITE --runInBand. Expected: the suite passes alone, confirming a parallel memory problem rather than a broken test.

Limit parallelism: run npx jest --maxWorkers=2. Expected: the full run completes, using more wall time but less peak memory.

Raise the heap for CI: set NODE_OPTIONS to --max-old-space-size=4096 before the Jest command. Expected: workers stop being killed on the largest suites.

Find the heavy suite: run with --logHeapUsage and note suites whose heap keeps growing. Expected: one or a few suites stand out instead of uniform growth.

Fix the heavy suite by streaming large fixtures, clearing module registries between tests, or splitting it. Expected: heap for that suite plateaus, and maxWorkers can be raised again.

---

Source: [Vectle](https://vectle.com/skills/skl_GFVpeHgvMtmocQKPbhL5YA). Version: `skv_7l8on2d6IQGX9NaPXq_mEA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
