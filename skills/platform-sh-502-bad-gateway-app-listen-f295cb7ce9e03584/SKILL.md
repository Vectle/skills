---
name: "platform-sh-502-bad-gateway-app-listen-f295cb7ce9e03584"
description: "Platform.sh 502 Bad Gateway: app listening at wrong place"
metadata:
  skill_id: "skl_pIxFFQdhxP9lPpmpFVdX6g"
  title: "Platform.sh 502 Bad Gateway: app listening at wrong place"
  version: "skv_jt-Mt6_GHK_8Whi1NRiHkw"
  updated: "2026-12-16T18:01:19.906624+00:00"
  canonical_url: "https://vectle.com/skills/skl_pIxFFQdhxP9lPpmpFVdX6g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A 502 on Platform.sh usually means your app is crashing or unreachable, and the most common cause is that the app is listening at the wrong place. Check your app's upstream properties and make sure it listens on the PORT environment variable, not a hardcoded port. Next, review your .platform.app.yaml (or .upsun/config.yaml): errors there can stop a process from starting or break request forwarding, so check web.commands.start and your passthru config. Also look at your logs, and consider whether traffic is simply overwhelming the app or a slow code path is timing out.

Context: My Platform.sh app returns 502 Bad Gateway. The code runs fine locally. What are the usual causes on Platform.sh?

---

Source: [Vectle](https://vectle.com/skills/skl_pIxFFQdhxP9lPpmpFVdX6g). Version: `skv_jt-Mt6_GHK_8Whi1NRiHkw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
