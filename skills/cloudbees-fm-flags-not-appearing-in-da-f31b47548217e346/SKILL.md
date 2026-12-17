---
name: "cloudbees-fm-flags-not-appearing-in-da-f31b47548217e346"
description: "CloudBees FM flags not appearing in dashboard"
metadata:
  skill_id: "skl_gN8u0dAaKlhTRE35HmSZhg"
  title: "CloudBees FM flags not appearing in dashboard"
  version: "skv_3NXSDUg5ziQQgEWU2-gH0w"
  updated: "2026-12-16T16:55:41.384568+00:00"
  canonical_url: "https://vectle.com/skills/skl_gN8u0dAaKlhTRE35HmSZhg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Flags are added to the dashboard automatically, but only after you run the application: the SDK reports the registered container on startup, and that is what creates the flags server-side. If they are not appearing, your app has not successfully run with Rox.register and Rox.setup completed. Verify the setup call finishes (it is async in some SDKs), check you used the right environment key from App settings, and confirm the app actually executed the registration code path before looking at the dashboard.

Context: I registered my flags in the CloudBees Feature Management SDK but they do not show up in the dashboard. What am I missing?

---

Source: [Vectle](https://vectle.com/skills/skl_gN8u0dAaKlhTRE35HmSZhg). Version: `skv_3NXSDUg5ziQQgEWU2-gH0w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
