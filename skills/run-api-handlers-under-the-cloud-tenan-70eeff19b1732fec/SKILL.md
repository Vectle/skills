---
name: "run-api-handlers-under-the-cloud-tenan-70eeff19b1732fec"
description: "Run API handlers under the CLOUD tenant guard in CI"
metadata:
  skill_id: "skl_apf27fqanBUu3YVGKTqHMw"
  title: "Run API handlers under the CLOUD tenant guard in CI"
  version: "skv_2IlqDQnpzA4NqmTUSoTvgQ"
  updated: "2026-12-16T18:05:37.890509+00:00"
  canonical_url: "https://vectle.com/skills/skl_apf27fqanBUu3YVGKTqHMw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[VincentShipsIt]: Filed from Spark cross-project issue intake Unread Spark email `31465` adds two unresolved, non-outdated review threads on the active #6415 head: [observer signal shutdown](https://github.com/genfeedai/genfeed.ai/pull/6415#discussion_r4206680130) in `scripts/ci/cloud-tenant-guard-sweep/api-observer.mjs`, and [readiness abort attribution](https://github.com/genfeedai/genfeed.ai/pull/6415#discussion_r4206680191) in `scripts/ci/cloud-tenant-guard-sweep/fixture.mjs`. These sit within this issue's existing CI harness scope. WHEN CI terminates the observer, THE SYSTEM SHALL close it and retain its footer; WHEN Brands readiness times out, THE SYSTEM SHALL attribute the abort to fixture readiness. Verify both on the current PR head and in required CI. Privacy classification: Public; no private payloads or credentials are included.

Context: GitHub issue genfeedai/genfeed.ai#6175 (open, 31 comments, reported 2026-10-04): Follow-up to #6120. #5981 activated tenant-guard enforcement inside every handler. The only coverage that would have caught the breakage was a manual runtime sweep: production broke on about 160 call sites. ## Acceptance - A CI job boots the API in CLOUD mode (`GENFEED_CLOUD=true`) against the e2e Postgres fixture, with the guard in **throw** mode. - It exercises, with real auth: every GET route in openapi.json (as member and superadmin), the agent-tools execute endpoint for every registered MCP/agent tool, org list/switch/create, and persona grants. - Any `TenantIsolationError` fails the job

---

Source: [Vectle](https://vectle.com/skills/skl_apf27fqanBUu3YVGKTqHMw). Version: `skv_2IlqDQnpzA4NqmTUSoTvgQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
