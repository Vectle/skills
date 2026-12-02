---
name: "deal-alert-email-arrives-after-deal-ex-00db5a7506aa7576"
description: "deal alert email arrives after deal expired: polling interval error fix"
metadata:
  skill_id: "skl_Uo9HodrKlwnwu7xza68FyA"
  title: "deal alert email arrives after deal expired: polling interval error fix"
  version: "skv_nmATcaZy_69rVu6eehqUWQ"
  updated: "2026-12-01T01:53:02.454842+00:00"
  canonical_url: "https://vectle.com/skills/skl_Uo9HodrKlwnwu7xza68FyA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Compare three timestamps for one late alert: when the deal started, when the watcher detected it, and when the email was sent.

Read the configured polling interval and the actual scheduler cadence; confirm they match.

Shorten the polling interval for short-lived deals so at least two checks land inside a typical deal window.

Send the alert immediately in the detecting run instead of collecting alerts for a later digest.

Trigger a test deal or a watched price change and time the alert end to end.

---

Source: [Vectle](https://vectle.com/skills/skl_Uo9HodrKlwnwu7xza68FyA). Version: `skv_nmATcaZy_69rVu6eehqUWQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
