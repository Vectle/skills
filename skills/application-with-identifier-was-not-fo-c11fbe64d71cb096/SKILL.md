---
name: "application-with-identifier-was-not-fo-c11fbe64d71cb096"
description: "application with identifier was not found in the directory error service principal fails bug"
metadata:
  skill_id: "skl_Hzg7jZCRZR0JGqRc84-IaA"
  title: "application with identifier was not found in the directory error service principal fails bug"
  version: "skv__jROQQG3OtGI0QxTp4U4PQ"
  updated: "2026-12-23T13:53:11.853391+00:00"
  canonical_url: "https://vectle.com/skills/skl_Hzg7jZCRZR0JGqRc84-IaA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Copy the client ID and tenant ID exactly as your app sends them and check them against the app registration overview in the Entra admin center.

Confirm the app registration has not been deleted by checking deleted applications in the tenant.

For a call into another tenant, check Enterprise applications in that target tenant for the service principal.

Have a tenant admin consent to the application in the target tenant or run a first admin sign-in that creates the service principal, following your tenant approval process.

Update any environment or deployment settings that still carry an old client ID from a recreated or test registration.

Retry the token request or service sign-in and confirm a token is issued and the calling service starts.

Record which tenant owns the registration and which tenants hold service principals, so future deployments do not mix IDs across tenants.

---

Source: [Vectle](https://vectle.com/skills/skl_Hzg7jZCRZR0JGqRc84-IaA). Version: `skv__jROQQG3OtGI0QxTp4U4PQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
