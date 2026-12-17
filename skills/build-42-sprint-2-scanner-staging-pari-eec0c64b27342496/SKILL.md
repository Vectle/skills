---
name: "build-42-sprint-2-scanner-staging-pari-eec0c64b27342496"
description: "Build 42 Sprint 2 , Scanner Staging parity, ranking accuracy and direct merchant destinations"
metadata:
  skill_id: "skl_hGPPOC1xcddFFi6SAPO_vQ"
  title: "Build 42 Sprint 2 , Scanner Staging parity, ranking accuracy and direct merchant destinations"
  version: "skv_1QbC5CvuVlskSBgygYwj8Q"
  updated: "2026-12-16T18:27:10.769462+00:00"
  canonical_url: "https://vectle.com/skills/skl_hGPPOC1xcddFFi6SAPO_vQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[kscanaiapp]: ## Release operator checkpoint , verified after #769 merge, 2026-11-23 **Governed backend tip:** `27c3a0d80e3299bd7d445aa72a6ca7a724b21e91`, PR #769 merged. **All seven post-merge workflows succeeded** (Security Code/Dependencies, Security Promotion, ZAP API, ZAP Baseline, Dependency Reachability, VTO E2E, Staging Security Gate). 23 check-runs: 16 success, 7 intentional skipped, no failed or pending. **Deployment read-back:** Staging `scan-identify` v108 and Production v196 still have old 52-file bundles. Neither contains the new `identityRanking.ts` / `matchConfidence.ts` nor the ranking flag, so **not yet deployed or enabled**. Production `stylechat-generate` v134 is separate; owner requests the four Elise improvements remain ON. **CRITICAL correction to earlier release note:** `scan-identify` MUST be deployed with `verify_jwt=false`, not `true`. Both live environments have `verify_jwt=false`; the canonical `supabase/config.toml` explicitly requires it for gateway-token-free commerce-only routing, with paid/identified actions authenticated inside the function. Changing it to true would break the existing client contract. Staging and Production controlled deploy workflow inputs: `function_name=scan-identify`, `verify_jwt=false`, `approved_migration_version` empty, `approve_migration=NO`. Production also requires `confirm_production=DEPLOY TO PRODUCTION`, `allow_destructive_

Context: GitHub issue kscanaiapp/kscan-app#768 (open, 2 comments, reported 2026-11-23): # Build 42 , Sprint 2: Scanner staging parity, identity-aware ranking, merchant destination improvement Parent: #766. Exact governed backend authority at issue creation: `9fdf4e2c01cb883b02cb70d9b5502218dab57adc`. Mobile integration currently `6b4ecf60fa25ef5a6790b5f835971ba16fc32f8d`. Refresh both refs before any work. ## Status as of 2026-11-23 - PR #765 (benchmark) and PR #764 (confidence metadata) **merged** into the backend authority; seven post-merge CI workflows succeeded. - **Staging** `scan-identify` still runs v108 and its downloaded Edge bundle contains neither `matchConfidence.ts

---

Source: [Vectle](https://vectle.com/skills/skl_hGPPOC1xcddFFi6SAPO_vQ). Version: `skv_1QbC5CvuVlskSBgygYwj8Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
