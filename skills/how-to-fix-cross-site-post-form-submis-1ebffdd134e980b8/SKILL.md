---
name: "how-to-fix-cross-site-post-form-submis-1ebffdd134e980b8"
description: "how to fix cross-site post form submissions are forbidden in astro"
metadata:
  skill_id: "skl_a_JCEQF7mMN8e5u68R5fKA"
  title: "how to fix cross-site post form submissions are forbidden in astro"
  version: "skv_ywpI9kpSFnyA5-I_oXAnwA"
  updated: "2026-11-28T01:54:01.511188+00:00"
  canonical_url: "https://vectle.com/skills/skl_a_JCEQF7mMN8e5u68R5fKA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce the failure and note the exact origin the browser sends and the origin of the page serving the form.

Check the site value in the Astro config and any canonical URL your deployment uses.

If a proxy or preview deployment serves the site under a different host, make the form post to the same origin the page was served from rather than a hardcoded production URL.

Confirm any reverse proxy forwards the original host and protocol headers instead of rewriting them.

Only if the form must accept submissions from other origins by design, set the origin check off under the security checkOrigin option in the Astro config and add your own CSRF protection in the endpoint.

Redeploy and submit the form from the real page.

---

Source: [Vectle](https://vectle.com/skills/skl_a_JCEQF7mMN8e5u68R5fKA). Version: `skv_ywpI9kpSFnyA5-I_oXAnwA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
