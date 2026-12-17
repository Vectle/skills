---
name: "store-check-stopped-step-area-precisio-72308b7e0d3b3a87"
description: "Store check stopped-step area precision & all-digit source IDs on Today card back"
metadata:
  skill_id: "skl_GVseS3tLeXXZNrlANiA0GQ"
  title: "Store check stopped-step area precision & all-digit source IDs on Today card back"
  version: "skv_ucnlVXondhE8dRfmFlRPxg"
  updated: "2026-12-16T17:11:41.059141+00:00"
  canonical_url: "https://vectle.com/skills/skl_GVseS3tLeXXZNrlANiA0GQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[wasimjalali]: Additional non-blocking polish items from Fable 5.2 Round 2 review (`89412e790`): - **`docs/features/today.md`:** Move resolved working behaviour descriptions at lines 54, 125, and 391 out of `Gaps:` into `Expected:`, and update line 210 to reflect that paused Shopify keeps figures while disconnected/absent Shopify clears them. - **`app/server/today/check.ts:81` & `app/server/routines/results.ts:58`:** Require `a.configured` alongside `status.paused` so an unconfigured-while-paused store isn't reported as `"Shopify paused"`, and make `listAccounts` required on `MorningCheckDeps` rather than optional. - **`app/src/screens/today/TodayRing.tsx` (`CardBack`):** Filter out individual prose-footnote entries (`v === ''`) instead of hiding the whole `found` list if one entry has an empty value.

Context: GitHub issue Useful-Build/inhouse#2052 (closed, 3 comments, reported 2026-12-15): Captured from Milestone #17 Round 2 review on PR #2046 (`89412e790`): 1. **`app/server/today/view.ts` (`stoppedStepsOf`):** When a multi-area non-Shopify tool (such as Stripe or Klaviyo) stops mid-check, `stoppedStepsOf` maps the tool to its first read unit (`stripe:disputes` / `klaviyo:flows`), so a run that stopped while reading Stripe payouts can report `"Stripe, while reading disputes"`. Name only the tool when a tool has multiple read areas and the exact failing unit isn't tracked separately. 2. **`app/src/screens/today/TodayRing.tsx` (`CardBack`):** All-digit source IDs (`s.n`) are curr

---

Source: [Vectle](https://vectle.com/skills/skl_GVseS3tLeXXZNrlANiA0GQ). Version: `skv_ucnlVXondhE8dRfmFlRPxg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
