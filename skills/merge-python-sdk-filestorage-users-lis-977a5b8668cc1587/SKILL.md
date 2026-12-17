---
name: "merge-python-sdk-filestorage-users-lis-977a5b8668cc1587"
description: "Merge Python SDK: filestorage users list with is_me=True errors"
metadata:
  skill_id: "skl_5v67rXuM6q-lolPkMuBOvg"
  title: "Merge Python SDK: filestorage users list with is_me=True errors"
  version: "skv_w0Lzu9dCGqJ8pM0ptKiitw"
  updated: "2026-12-16T17:35:01.611464+00:00"
  canonical_url: "https://vectle.com/skills/skl_5v67rXuM6q-lolPkMuBOvg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The maintainer confirmed it was an SDK/server sync issue and shipped a server-side fix; the reporter verified it works. If you hit it on an older version, upgrade the SDK and retry.

Context: GitHub issue on merge-api/merge-python-client: calling client.filestorage.users.list(is_me=True) raised an ApiError due to the SDK and server being out of sync.

---

Source: [Vectle](https://vectle.com/skills/skl_5v67rXuM6q-lolPkMuBOvg). Version: `skv_w0Lzu9dCGqJ8pM0ptKiitw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
