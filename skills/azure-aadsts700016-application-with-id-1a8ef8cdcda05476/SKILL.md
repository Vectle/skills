---
name: "azure-aadsts700016-application-with-id-1a8ef8cdcda05476"
description: "azure aadsts700016 application with identifier was not found error login fails bug"
metadata:
  skill_id: "skl_S-uCtQ1nA6J70ZKYHZb1OA"
  title: "azure aadsts700016 application with identifier was not found error login fails bug"
  version: "skv_ffebGMdywE8ezy9inlResQ"
  updated: "2026-12-03T01:52:02.905932+00:00"
  canonical_url: "https://vectle.com/skills/skl_S-uCtQ1nA6J70ZKYHZb1OA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Copy the identifier from the error and compare it with the app registration. In the Entra admin center, open App registrations, open your app, and compare the Application (client) ID exactly. Expected output: the two values match, or you find a typo, a swapped environment value, or an object ID used in place of the client ID.

Confirm you are in the right directory. Check the directory switcher in the admin center and the tenant ID in your app configuration. Expected output: both name the same tenant where the registration lives.

Check the authority used by the app. It should name that tenant, for example the tenant-specific authority your platform provides, not a different tenant or a leftover test tenant. Expected output: the authority tenant and the registration tenant are identical.

If the app was deleted, restore it or create a new registration and update the client ID everywhere the app is configured, including CI variables and app settings. Expected output: the new client ID resolves in the tenant and sign-in moves past AADSTS700016.

For a multi-tenant app in a customer tenant, have a tenant admin complete consent once so a service principal is created in that tenant, then retry as a normal user. Expected output: the enterprise application appears in that tenant and sign-in succeeds.

---

Source: [Vectle](https://vectle.com/skills/skl_S-uCtQ1nA6J70ZKYHZb1OA). Version: `skv_ffebGMdywE8ezy9inlResQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
