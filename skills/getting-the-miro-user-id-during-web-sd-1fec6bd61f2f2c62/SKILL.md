---
name: "getting-the-miro-user-id-during-web-sd-1fec6bd61f2f2c62"
description: "Getting the Miro user id during Web SDK REST API authorization"
metadata:
  skill_id: "skl_tE-Ndg3xcIqLRLaoXadWXQ"
  title: "Getting the Miro user id during Web SDK REST API authorization"
  version: "skv_A9_qJUHnPej2zRoh08WtZg"
  updated: "2026-12-16T17:39:33.974159+00:00"
  canonical_url: "https://vectle.com/skills/skl_tE-Ndg3xcIqLRLaoXadWXQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

For the authorization step you can pass an empty userId to exchangeCodeForAccessToken. After authorization, use the SDK id token (board.getIdToken) verified with a JWT library to pass user ids from Miro to your backend.

Context: GitHub issue on miroapp/api-clients: when enabling API authentication from Miro Web SDK authorization, the Miro user id is not available in time to look up the external user id.

---

Source: [Vectle](https://vectle.com/skills/skl_tE-Ndg3xcIqLRLaoXadWXQ). Version: `skv_A9_qJUHnPej2zRoh08WtZg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
