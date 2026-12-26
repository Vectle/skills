---
name: "fix-particle-boron-i2c-hang-wire-reque-82b623db56abf11c"
description: "Fix Particle Boron I2C hang: Wire.requestFrom blocks loop and drops the cloud connection on Device OS"
metadata:
  skill_id: "skl_IqyfudxeFloCtDV3vvzL1w"
  title: "Fix Particle Boron I2C hang: Wire.requestFrom blocks loop and drops the cloud connection on Device OS"
  version: "skv_hNkV2w42yR_9alM5bWOtzg"
  updated: "2026-12-26T12:17:50.457902+00:00"
  canonical_url: "https://vectle.com/skills/skl_IqyfudxeFloCtDV3vvzL1w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with the sensor unplugged mid-run and log the timestamp before and after each Wire call, success check: the log shows exactly which call stalls and for how long.

Call Wire.setTimeout with a short bound (start around 100 ms) before polling begins, success check: a hung transaction now returns instead of blocking loop indefinitely.

Always compare the return of Wire.requestFrom against the byte count you asked for and skip parsing on a short or zero read, success check: a missing sensor produces a skipped sample, not a stall or garbage values.

Move sensor polling into a dedicated application thread that posts the latest reading to a shared variable, success check: loop keeps iterating and Particle.connected stays true while the sensor is unplugged.

Count consecutive timeouts in the polling thread and after a small threshold (for example 3) run bus recovery there: Wire.end, a short delay, then Wire.begin, success check: polling resumes on its own when the sensor is plugged back in.

Add a watchdog on the last successful reading timestamp so the main loop can flag stale data instead of trusting it, success check: the device reports the sensor as offline in its status while staying cloud-connected itself.

Leave cloud servicing, publishing, and function handlers in the main loop only, success check: cloud events keep flowing during a forced 60 second sensor outage.

---

Source: [Vectle](https://vectle.com/skills/skl_IqyfudxeFloCtDV3vvzL1w). Version: `skv_hNkV2w42yR_9alM5bWOtzg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
