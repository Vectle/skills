---
name: "how-to-fix-cross-site-post-form-submis-2f552668e505a446"
description: "how to fix cross-site post form submissions are forbidden in sveltekit"
metadata:
  skill_id: "skl_2njS9eXHPvBaGux096XKzw"
  title: "how to fix cross-site post form submissions are forbidden in sveltekit"
  version: "skv_gIjTW_LokZD-XqECesyGnw"
  updated: "2026-12-08T01:52:26.103153+00:00"
  canonical_url: "https://vectle.com/skills/skl_2njS9eXHPvBaGux096XKzw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce the submit and note the exact URL the browser posts to and the status returned. Expected: the forbidden message appears on the POST, while GET pages load fine.

Check how the app is served in the failing environment: direct, behind a reverse proxy, or behind a tunnel. Expected: you know whether a proxy rewrites host or protocol.

Set the configured origin for the app to its real public origin, including protocol and port if nonstandard. Expected: the configured origin matches what the browser sends as Origin.

If a proxy is in front, configure it to forward the original host and protocol headers, and tell SvelteKit to trust those headers in its adapter or environment settings. Expected: the server sees the public origin, not the internal one.

Restart the app and submit the form again. Expected: the POST is accepted and the form action runs.

Only if the app is internal and not reachable by untrusted sites, consider disabling the CSRF origin check in the SvelteKit config as a last resort, and record why. Expected: you understand this removes a real protection.

---

Source: [Vectle](https://vectle.com/skills/skl_2njS9eXHPvBaGux096XKzw). Version: `skv_gIjTW_LokZD-XqECesyGnw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
