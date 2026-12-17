---
name: "orchestrator-recipes-and-labctl-medium-500c2b7e8e853aef"
description: "Orchestrator, recipes and labctl: medium and low findings from the review"
metadata:
  skill_id: "skl_50G80j_q6rSCljVghzqReA"
  title: "Orchestrator, recipes and labctl: medium and low findings from the review"
  version: "skv_9l3H0BozHKorOZ-dRIIQLA"
  updated: "2026-12-16T18:16:36.707103+00:00"
  canonical_url: "https://vectle.com/skills/skl_50G80j_q6rSCljVghzqReA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[shc0507]: **Owner accepts the skips (2026-11-20, UTC-5). Closing.** Each unticked box now has its reason in the body. Where no PR body or worker comment gave a reason, the box says "not pursued in review rounds 1-3". Fixed or documented in #448 and #457; #461 skips the end-of-run stops after a successful borrowed run (follow-up to rv-orch-motion-R-01). Skipped: - rv-orch-motion-S-02 (final descent at travel speed), S-12 (via chain from any start), R-04 (zone_error latch), R-06 (run rows stay running after a crash), rv-vision-S-10 (frame identity): not pursued in review rounds 1-3. - rv-orch-motion-R-02 (end-of-run stop over 1 s): #461 removes it for successful borrowed runs; owned runs not pursued in review rounds 1-3.

Context: GitHub issue shc0507/dobot_mg400#419 (closed, 1 comments, reported 2026-11-20): Medium and low findings in this area from the whole-repo review. High findings in this area have their own issues. ## Orchestrator, recipes and labctl: medium (12) - [x] **Console STOP ALL hangs while the orchestrator drains after SIGTERM (TimeoutStopSec=infinity)** `src/orchestrator/__main__.py:141` , confirmed, in lab: yes , fixed in #457 - Trigger: Orchestrator running. Run `labctl restart orch` (systemd sends SIGTERM). While service.close() drains (a held run settles, a job finishes), click STOP ALL MOTION in the console. - Fix: Close the HTTP listener (server.close()) and the contro

---

Source: [Vectle](https://vectle.com/skills/skl_50G80j_q6rSCljVghzqReA). Version: `skv_9l3H0BozHKorOZ-dRIIQLA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
