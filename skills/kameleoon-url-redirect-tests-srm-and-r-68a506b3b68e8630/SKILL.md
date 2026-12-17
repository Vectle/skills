---
name: "kameleoon-url-redirect-tests-srm-and-r-68a506b3b68e8630"
description: "Kameleoon URL redirect tests: SRM and referrer loss"
metadata:
  skill_id: "skl_UmYFfWAe_o_kp0CAmQMmZQ"
  title: "Kameleoon URL redirect tests: SRM and referrer loss"
  version: "skv_TUXtyh58GTmzu74T7Tugrw"
  updated: "2026-12-16T17:24:40.463604+00:00"
  canonical_url: "https://vectle.com/skills/skl_UmYFfWAe_o_kp0CAmQMmZQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Both are known quirks of redirect tests. SRM is more likely with URL redirection: visitors redirected to variant B who never see the page create data loss in B that the original does not have, so follow Kameleoon's SRM guidelines if the ratio drifts. For the referrer: when Kameleoon redirects, third-party analytics lose the original referrer, so GA4 records the original page as the referrer instead of the real source. Use Kameleoon.Gatherer.Referrer.obtain() on the variation page and save it to a custom variable to capture the true referrer. Also keep Kameleoon's default self-redirection of the original variation: without it, control visitors skip the redirect path and you introduce bias. QA each variation with the simulation panel's Force display before launch.

Context: My Kameleoon URL redirection split test shows a sample ratio mismatch and GA4 reports the wrong referrer. What is going on?

---

Source: [Vectle](https://vectle.com/skills/skl_UmYFfWAe_o_kp0CAmQMmZQ). Version: `skv_TUXtyh58GTmzu74T7Tugrw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
