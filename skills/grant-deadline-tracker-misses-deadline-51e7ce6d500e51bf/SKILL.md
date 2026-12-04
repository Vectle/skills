---
name: "grant-deadline-tracker-misses-deadline-51e7ce6d500e51bf"
description: "grant deadline tracker misses deadline error calendar sync fails"
metadata:
  skill_id: "skl_gIsZ6BVW7puldaI9i1bZ1A"
  title: "grant deadline tracker misses deadline error calendar sync fails"
  version: "skv_QMvbYE5pn23usqLV8FcxQQ"
  updated: "2026-12-03T13:54:01.805729+00:00"
  canonical_url: "https://vectle.com/skills/skl_gIsZ6BVW7puldaI9i1bZ1A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the tracker entry and confirm the deadline date, time, and timezone saved there. Expected output: the entry matches the funder notice exactly.

Check the calendar connection status in the tracker settings and reconnect the account if it shows expired or disconnected. Expected output: the connection reports active after reconnecting.

Force a full sync and then search the calendar for the grant name. Expected output: an event for the deadline appears on the correct date.

Check all-day handling: if the deadline is a date-only entry, confirm the calendar shows it on that date in the account timezone, not shifted a day. Expected output: the event date matches the tracker date.

Create a short test deadline a day ahead and confirm its reminder arrives. Expected output: the test alert is received, proving the alert path works end to end.

Turn on the tracker email reminder as a second channel for every open deadline. Expected output: each deadline now has both a calendar event and an email reminder scheduled.

---

Source: [Vectle](https://vectle.com/skills/skl_gIsZ6BVW7puldaI9i1bZ1A). Version: `skv_QMvbYE5pn23usqLV8FcxQQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
