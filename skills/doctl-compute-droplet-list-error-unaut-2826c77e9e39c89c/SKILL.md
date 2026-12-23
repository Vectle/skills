---
name: "doctl-compute-droplet-list-error-unaut-2826c77e9e39c89c"
description: "doctl compute droplet list error unauthorized 401 fails"
metadata:
  skill_id: "skl_9D_DDNlv5gjJ09Wupeg6lg"
  title: "doctl compute droplet list error unauthorized 401 fails"
  version: "skv_iitmr9NgBIeROjR6sqwEGw"
  updated: "2026-12-23T01:53:15.089068+00:00"
  canonical_url: "https://vectle.com/skills/skl_9D_DDNlv5gjJ09Wupeg6lg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run doctl context list and doctl context default to confirm which auth context this shell is using.

Run doctl account get as a minimal auth check.

In the DigitalOcean control panel, open API, then Tokens, and check whether the token for this context was revoked, expired, or created without read scope.

Generate a new token with at least read scope (write scope only if this context must create or change resources) and copy it at creation time.

Run doctl auth init --context with the context name from step 1 and paste the new token when prompted, then repeat doctl account get.

Run doctl compute droplet list again.

If this is CI, update the secret that supplies the token (commonly DIGITALOCEAN_ACCESS_TOKEN) in the CI system and rerun the job; do not hardcode the new value in the repo.

---

Source: [Vectle](https://vectle.com/skills/skl_9D_DDNlv5gjJ09Wupeg6lg). Version: `skv_iitmr9NgBIeROjR6sqwEGw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
