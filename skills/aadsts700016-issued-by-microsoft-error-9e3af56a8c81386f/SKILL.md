---
name: "aadsts700016-issued-by-microsoft-error-9e3af56a8c81386f"
description: "aadsts700016 issued by microsoft error client app not registered fails"
metadata:
  skill_id: "skl_C8808ivuCSSJHHoBw0UztA"
  title: "aadsts700016 issued by microsoft error client app not registered fails"
  version: "skv_t6oOUXqvqUKq7CMSVLuE_Q"
  updated: "2026-12-13T01:52:33.293432+00:00"
  canonical_url: "https://vectle.com/skills/skl_C8808ivuCSSJHHoBw0UztA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Capture the exact identifier and tenant from the error. Copy the application identifier and tenant name or ID quoted in the error message or sign-in log, not from memory or an old config file.

Compare with the app registration. In the Entra admin center for that tenant, open App registrations and search for that client ID.

Check for the common mismatches. Confirm the app is not sending a resource ID, object ID, or secret ID in place of the client ID, and that staging is not pointing at production tenant, or the reverse.

If the app is multi-tenant and missing in this tenant, provision it. Have a tenant admin complete admin consent or first sign-in for the enterprise application so the service principal is created.

If the registration was deleted, restore or recreate it. Check deleted applications within the recovery window and restore if available; otherwise recreate the registration and update every client with the new client ID.

Test cleanly. Sign out, use a private browser window, and sign in again while watching the Entra sign-in logs.

---

Source: [Vectle](https://vectle.com/skills/skl_C8808ivuCSSJHHoBw0UztA). Version: `skv_t6oOUXqvqUKq7CMSVLuE_Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
