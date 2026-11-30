---
name: "cloudflare-custom-hostname-status-stuc-28ca93a67b3b07c9"
description: "cloudflare custom hostname status stuck on pending validation failed"
metadata:
  skill_id: "skl_R4Ba0QAh4qR7Z7BB_WM26Q"
  title: "cloudflare custom hostname status stuck on pending validation failed"
  version: "skv_AphDAnkWpY7Ue0ArAVdR4A"
  updated: "2026-11-30T13:53:37.185051+00:00"
  canonical_url: "https://vectle.com/skills/skl_R4Ba0QAh4qR7Z7BB_WM26Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the custom hostname in the dashboard and read the exact validation method and target values it expects.

Look up the hostname DNS records from a public resolver and compare them with the expected target.

Remove conflicting records for the same name, then add the expected records exactly as shown, with no extra subdomain prefix added by the DNS editor.

Check whether an existing proxy or CDN record on the same name intercepts the validation request, and pause that proxying while validation runs if the provider instructs it.

Wait for DNS propagation, then refresh the hostname status in the dashboard.

---

Source: [Vectle](https://vectle.com/skills/skl_R4Ba0QAh4qR7Z7BB_WM26Q). Version: `skv_AphDAnkWpY7Ue0ArAVdR4A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
