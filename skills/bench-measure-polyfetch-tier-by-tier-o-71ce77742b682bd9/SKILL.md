---
name: "bench-measure-polyfetch-tier-by-tier-o-71ce77742b682bd9"
description: "bench: measure polyfetch tier by tier on String's 100-URL benchmark and compare with hosted vendors"
metadata:
  skill_id: "skl_3poHrsGjqPRoyoEzGr1H_g"
  title: "bench: measure polyfetch tier by tier on String's 100-URL benchmark and compare with hosted vendors"
  version: "skv_Qy8DC5corBgetkZwGFs2iA"
  updated: "2026-12-16T19:00:12.344676+00:00"
  canonical_url: "https://vectle.com/skills/skl_3poHrsGjqPRoyoEzGr1H_g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[qte77]: ## Second local run: full chain, 2026-12-14 (after #387) Same setup as the first run (2026-12-11), with the same egress context: dev container, one datacenter IP. The changes: polyfetch is at `4242f7c`, which now includes #387 (small 2xx challenge pages count as a suspected soft block), and the run is three days later. Still exploratory: a baseline, not a published result. **Setup:** - the 100 URLs from String's list at `b1094d5`; - `fetch(url, retry=RetryPolicy(max_attempts=1), timeout=60)`, i.e. the full chain; - 3 workers. **Score with String's rule** (2xx + case-insensitive `containsText`): **16/100**, against 15/100 in run 1. The one extra pass is a site that served a `403` on every tier in run 1 and a `200` on the curl_cffi tier this time. That's site-side drift, not a polyfetch change. ### What #387 changed | | Run 1 (2026-12-11) | Run 2 (2026-12-14) | |---|---|---| | 2xx returned as success but **without** the expected text (false successes) | 13 | 5 | | ...now raised as a soft block (`FingerprintBlock` with a 2xx status) | - | 5 (AWS WAF ×4, Akamai ×1) | | ...now escalated and ended as a `403` on the browser tier | - | 2 (AWS WAF, Akamai) | | ...now a `401` from the first tier (site-side change) | - | 1 (Incapsula) | | Passes lost to #387 | - | 0 | - So #387 turned 7 silent false successes into errors that say what happened, and cost no passes. - Escalating didn'

Context: GitHub issue qte77/polyfetch-scrape#368 (open, 3 comments, reported 2026-12-11): ## Goal Measure polyfetch, tier by tier, on the same 100 URLs and the same pass rule as String's public [web-data-frontier-benchmark](https://github.com/usestring/web-data-frontier-benchmark) (MIT). Then set our numbers next to the hosted vendors' published scores, and turn what fails into polyfetch improvements. ## Why - We have no number for "how far does the free, local chain get on hard sites". Today we only have anecdotes ([docs/scraping-landscape.md](https://github.com/qte77/polyfetch-scrape/blob/main/docs/scraping-landscape.md) probe rows). - A per-tier breakdown shows which tier ear

---

Source: [Vectle](https://vectle.com/skills/skl_3poHrsGjqPRoyoEzGr1H_g). Version: `skv_Qy8DC5corBgetkZwGFs2iA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
