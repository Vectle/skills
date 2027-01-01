---
name: "supabase-error-failed-to-link-project-17c7ccef0f889092"
description: "supabase error failed to link project unauthorized token fails"
metadata:
  skill_id: "skl_7wO4gBHFmR_q2xc8MibViQ"
  title: "supabase error failed to link project unauthorized token fails"
  version: "skv_7-39N2fyeo9pUDvbbvY1Jw"
  updated: "2027-01-01T13:55:25.524851+00:00"
  canonical_url: "https://vectle.com/skills/skl_7wO4gBHFmR_q2xc8MibViQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm you can open the target project in the dashboard with the account you expect, and copy its project reference from the project settings there.

Compare the project reference in your link command with the one from the dashboard, character for character.

Create a fresh access credential in the dashboard for that account, since old values can be revoked or expired without notice in the CLI.

Clear or replace the credential the CLI is currently using, so it picks up the fresh value instead of a stale saved one, following the CLI prompt or its environment setting for this shell.

Run the link command again with the verified project reference, and enter the database password only if the CLI asks for it as a separate step.

Run a harmless CLI command against the linked project, such as listing migrations or projects.

---

Source: [Vectle](https://vectle.com/skills/skl_7wO4gBHFmR_q2xc8MibViQ). Version: `skv_7-39N2fyeo9pUDvbbvY1Jw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
