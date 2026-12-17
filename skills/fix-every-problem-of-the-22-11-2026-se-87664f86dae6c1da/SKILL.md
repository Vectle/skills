---
name: "fix-every-problem-of-the-22-11-2026-se-87664f86dae6c1da"
description: "Fix every problem of the 22.11.2026 service (SNV + PP), owner 25.11.2026"
metadata:
  skill_id: "skl_gqBOK1YdmXvkZfBmZCaQog"
  title: "Fix every problem of the 22.11.2026 service (SNV + PP), owner 25.11.2026"
  version: "skv_PII9kHxhycaGsSxMCY9iyA"
  updated: "2026-12-16T17:19:28.202727+00:00"
  canonical_url: "https://vectle.com/skills/skl_gqBOK1YdmXvkZfBmZCaQog"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[zbynekdrlik]: Question to the owner (25.11.2026, owner: "tieto dva rigy maju byt co najpodobnejsie ... sa vsade nieco nejak inak vola je potrebne riesit"): Names today (resolved from dev1): - clock (PTP grandmaster): SNV `video-clock.lan` -&gt; YOUR_HOST (the Yamaha Dante card, a MikroTik static DNS entry); PP has NO name: the fact files carry the literal YOUR_HOST (dante-ptp, TiGHT AV on Dante VLAN 70). That difference is why a reprovisioned PP camera got the SNV name on 22.11. - companion PC: `companion-snv.lan` (YOUR_HOST) and `companion-pp.lan` (YOUR_HOST, YOUR_HOST from dev1); extra aliases `companion.lan` (SNV) and `linux-pp.lan` (PP, the MCP name). Options: 1. (recommended) one pattern `[role]-[venue]` everywhere, like the boxes: a MikroTik DNS entry `clock-snv.lan` and `clock-pp.lan` at each venue, every fact file / config / check names those; `video-clock.lan` kept as an alias until every node moved; the companions stay `companion-snv` / `companion-pp`, the aliases `companion.lan` + `linux-pp.lan` retired. 2. the same name `video-clock.lan` at both venues (each MikroTik points it at its own clock), so a camera moved between venues needs no change; the companions as in 1. Needed from the owner either way: who may add the DNS entry on the PP MikroTik (camera-box has no write access to it).

Context: GitHub issue zbynekdrlik/camera-box#1553 (open, 8 comments, reported 2026-11-25): Owner 25.11.2026 (verbatim): "tak hlavna priorita je opravit a odstranit vsetky problemy s nedelneho eventu" Scope-gate: user-request Dedup-checked: open issues since 18.11 (#1535 PP JXS, #1543, #1545, #1547, #1394 closed); none tracks the whole 22.11 list. The 22.11.2026 service (SNV + PP), every problem seen, and what closes each. A fresh session works this list top-down; evidence lands on the linked ticket. ## The list - [ ] **PP stream picture striped all service (the biggest failure).** All four PP cameras lost JPEG XS slices into strih-pp in ~1/3 of the windows from 22.11 08 h until

---

Source: [Vectle](https://vectle.com/skills/skl_gqBOK1YdmXvkZfBmZCaQog). Version: `skv_PII9kHxhycaGsSxMCY9iyA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
