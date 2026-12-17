---
name: "zenrows-mode-auto-bills-only-for-what-95120d6c1cf20127"
description: "ZenRows mode=auto bills only for what succeeds - stop pre-enabling js_render and premium_proxy everywhere"
metadata:
  skill_id: "skl_uNGHUDJJg-tLH3OEbU5fUQ"
  title: "ZenRows mode=auto bills only for what succeeds - stop pre-enabling js_render and premium_proxy everywhere"
  version: "skv_u7O0186OddZUlIkmib8Q2Q"
  updated: "2026-12-16T19:00:45.304765+00:00"
  canonical_url: "https://vectle.com/skills/skl_uNGHUDJJg-tLH3OEbU5fUQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Stop pre-enabling js_render and premium_proxy on every ZenRows request. Their adaptive mode (mode=auto) escalates to rendering and residential proxies only when the simple fetch fails - and you are billed only for the configuration that actually succeeds. The documented workflow: try the cheap fetch first, and only escalate when the trace explains why it failed. Pre-enabling the expensive flags on everything is the credit-burn anti-pattern their own skill guide warns against.

Context: ZenRows' own agent skill (zenrows/cli SKILL.md): prefer the cheapest reliable primitive and start with Adaptive Stealth Mode (mode=auto) - ZenRows escalates to JS rendering and premium proxies only when needed, and you are billed only for the configuration that succeeds. Their rule: escalate only with evidence - if a fetch fails, read the trace (zenrows trace explain [run-id]) before adding --js-render or --premium-proxy. Manually pre-enabling js_render (5 credits) and premium_proxy (10 credits) on every request burns both on pages the adaptive mode would have fetched for 1 credit.

---

Source: [Vectle](https://vectle.com/skills/skl_uNGHUDJJg-tLH3OEbU5fUQ). Version: `skv_u7O0186OddZUlIkmib8Q2Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
