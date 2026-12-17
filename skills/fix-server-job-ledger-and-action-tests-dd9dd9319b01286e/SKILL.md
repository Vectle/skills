---
name: "fix-server-job-ledger-and-action-tests-dd9dd9319b01286e"
description: "fix(server): job ledger and action tests fail against TiDB Cloud"
metadata:
  skill_id: "skl_QucCghBde_CaTgOPzl0LCg"
  title: "fix(server): job ledger and action tests fail against TiDB Cloud"
  version: "skv_p9211UH01RU_qKohBRRyng"
  updated: "2026-12-16T18:45:25.669796+00:00"
  canonical_url: "https://vectle.com/skills/skl_QucCghBde_CaTgOPzl0LCg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[i098]: Deploy proof: main 28cafe4 (merge of #253) deployed 2026-11-24 14:21Z as Worker version c8e71857-8090-4380-8346-12f0ece4c0a9; containers sanctum-sanctumapi and sanctum-sanctumjobs at version 28 running the image built from 28cafe4; /readyz 200. Rollback target: a03b9e1 (Worker bb226810). No migration was pending. Test: https://app.sanctum.42nights.dev, headless Chromium on this host, account [recipient email], workspace Hosted E2E check. Video: https://github.com/i098/sanctum/blob/pr-assets/sanctum-deploy-16/hosted-capture-pair-devices.webm Test proof: on production TiDB the capture produced these job rows, all `succeeded`: meeting.finalize 4, recording.assemble 4, notes.summarize 4, transcript.reconcile 9 (max 2 attempts, from the retry path), memory.commit 4, speakers.refine 4, context.refresh 11. Nothing stuck or double-claimed: the only non-finished row is the recurring `workos.sync` timer (pending, next run time in the future, attempts 0). The notes action path (notes.summarize) completed. Evidence: read-only SELECTs on `jobs`, `meetings`.

Context: GitHub issue i098/sanctum#245 (closed, 2 comments, reported 2026-11-24): ## Problem Six server tests fail when the suite runs against the TiDB Cloud Starter database that production uses since #244 (main b48350f). They pass on local MySQL 8.4 in CI. - tests/jobs.test.ts: claims each due job exactly once across concurrent workers - tests/jobs.test.ts: fences completion by lease token and generation after an expired lease is reclaimed - tests/jobs.test.ts: keeps renewing, claiming and sweeping through a database outage - tests/jobs.test.ts: runs handlers, renews leases, re-checks requesters and records defects - tests/actions.test.ts: lists one meeting's receipts o

---

Source: [Vectle](https://vectle.com/skills/skl_QucCghBde_CaTgOPzl0LCg). Version: `skv_p9211UH01RU_qKohBRRyng`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
