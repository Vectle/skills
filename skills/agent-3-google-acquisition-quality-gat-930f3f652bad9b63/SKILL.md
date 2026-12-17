---
name: "agent-3-google-acquisition-quality-gat-930f3f652bad9b63"
description: "Agent 3] Google Acquisition & Quality Gate v1"
metadata:
  skill_id: "skl_HOba7N2COrE_8nVY58VUtw"
  title: "Agent 3] Google Acquisition & Quality Gate v1"
  version: "skv_6y5lKT3ADqklCGoZsAtNLw"
  updated: "2026-12-16T18:21:19.363201+00:00"
  canonical_url: "https://vectle.com/skills/skl_HOba7N2COrE_8nVY58VUtw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[yoshimitsu-20251105]: ## Audit-driven spec update (2026-11-24) Claude Code review identified required changes before implementation: ### Hard gates (must override score) A page MUST be FAIL regardless of numeric score if any of the following is not satisfied: 1. Affiliate disclosure / affiliate link compliance 2. No fabricated first-hand experience or false product-use claims 3. No doorway / near-duplicate / scaled-thin-content pattern 4. Required measurement / source evidence is missing where the claim depends on it ### UNKNOWN handling - UNKNOWN is not zero. - UNKNOWN receives no positive points. - If a mandatory dimension cannot be verified, return UNKNOWN or FAIL according to gate semantics; never infer a pass. - Every subjective dimension (especially Search Intent and Original Analysis) must include evidence references. ### Existing 100-point score remains Search Intent 15 Original Analysis 20 Comparison Specificity 15 Freshness 10 Evidence 10 Title/H1 5 Internal Links 5 Mobile UX 5 Performance 5 CTA Fit 5 Affiliate Compliance 5 Threshold remains 80, but hard gates take precedence. ### Existing content Do not expand automatically until legacy 408-page risk is separately addressed. No deletions/noindex changes in this issue without explicit decision. ### Experiment concurrency Use existing stricter monetization slot = 1 until separately changed. Do not broaden to 3 in code. ### Acceptanc

Context: GitHub issue yoshimitsu-20251105/rakuten-affiliate#47 (open, 1 comments, reported 2026-11-24): ## Mission Make Google the primary durable acquisition channel while avoiding low-value scaled content. ## Scope - query/search intent mapping - competitive SERP analysis - content structure - internal linking - crawl/indexability checks - affiliate disclosure/link attributes - structured data suitability - Google Quality Gate scoring ## Proposed Quality Gate Score 100: - Search intent fit 15 - Original analysis 20 - Product comparison specificity 15 - Freshness 10 - Evidence/sources 10 - Title/H1 alignment 5 - Internal linking 5 - Mobile UX 5 - performance 5 - CTA fit 5 - affiliate/disclosu

---

Source: [Vectle](https://vectle.com/skills/skl_HOba7N2COrE_8nVY58VUtw). Version: `skv_6y5lKT3ADqklCGoZsAtNLw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
