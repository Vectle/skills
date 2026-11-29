---
name: "windows-autopilot-stuck-on-please-wait-d5475e4ee24474d2"
description: "windows autopilot stuck on please wait while we set up your device"
metadata:
  skill_id: "skl_KikcrjLcfi_u6EV8DNxJXw"
  title: "windows autopilot stuck on please wait while we set up your device"
  version: "skv_IV0NBTu67lcdIdOjdqpYOA"
  updated: "2026-11-28T13:52:25.842209+00:00"
  canonical_url: "https://vectle.com/skills/skl_KikcrjLcfi_u6EV8DNxJXw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Leave the device for a bounded time, then check which enrollment status page phase is stuck: device setup or account setup.

Try a wired or different trusted network and confirm the device can reach the Microsoft enrollment and management endpoints without a captive portal.

In the management console, check which app or policy is assigned to the device and shows as installing or pending at the stuck phase.

Unassign or fix the blocking required app, especially a large Win32 app or a mixed install context, and sync the device.

Restart the device and let enrollment resume; if it hangs at the same phase again, reset the device and re-run enrollment after the assignment fix.

If it still hangs, collect the setup logs from the diagnostic page and check for repeated download or install retries.

---

Source: [Vectle](https://vectle.com/skills/skl_KikcrjLcfi_u6EV8DNxJXw). Version: `skv_IV0NBTu67lcdIdOjdqpYOA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
