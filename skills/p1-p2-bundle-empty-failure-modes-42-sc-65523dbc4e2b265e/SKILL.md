---
name: "p1-p2-bundle-empty-failure-modes-42-sc-65523dbc4e2b265e"
description: "P1/P2 bundle: empty failure modes (#42), score freshness, billing SLO code gate, dead /v1 routes"
metadata:
  skill_id: "skl_FteGk00axZLN1n5b9MQmrA"
  title: "P1/P2 bundle: empty failure modes (#42), score freshness, billing SLO code gate, dead /v1 routes"
  version: "skv_v_fI-GMB4ZluXtOLxUa5Sw"
  updated: "2026-12-16T18:21:51.356814+00:00"
  canonical_url: "https://vectle.com/skills/skl_FteGk00axZLN1n5b9MQmrA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[supertrained]: ### Live URL acceptance (Oct 5 audit executor follow-up) **Empty FM (#42 residual):** - `GET https://api.rhumb.dev/v1/services/exa/score` (and Firecrawl / SendGrid) , empty `failure_modes` must not read as healthy; prefer `unknown`/`not_researched` - Site: `https://rhumb.dev/service/exa` (Pass 2: empty FM copy) **Score freshness:** - `GET https://api.rhumb.dev/v1/services/stripe/score` , `calculated_at=2026-04-03` stale; beachhead rescore + disclose age **Billing SLO code gate:** - `GET https://api.rhumb.dev/v1/billing/health` , live clean today; add test proving cannot return `operational` past published outbox SLO **Dead API aliases:** - `https://api.rhumb.dev/v1/categories` · `/v1/stats` · `/v1/agent-capabilities` → 404; alias or scrub docs/MCP refs **Public SoT:** 999 · 435 · 28 · 87. **Out of scope:** #59 · launch · paid execute (Tom).

Context: GitHub issue supertrained/rhumb#99 (open, 1 comments, reported 2026-10-06): Source: Oct 5 audit, Pass 1 §1.4, §3.1, §3.4 and Pass 2 row 11. Tom approved filing on 2026-10-05, if there's capacity. Split into separate issues when picked up. - [ ] **#42 empty failure modes (P1):** Exa, Firecrawl and SendGrid return `[]` from the score endpoint and on service pages ("No failure modes captured yet"). An empty array must not read as "no issues". Return an explicit `unknown` / `not_researched` state, and make the API, MCP and service page agree. Twilio (4) and Stripe (3) are fine. - [ ] **Score freshness (P1):** Stripe score `calculated_at=2026-04-03` is about 6 months old,

---

Source: [Vectle](https://vectle.com/skills/skl_FteGk00axZLN1n5b9MQmrA). Version: `skv_v_fI-GMB4ZluXtOLxUa5Sw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
