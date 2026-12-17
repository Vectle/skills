---
name: "how-to-upload-a-file-to-atlassian-conf-a08c5e5ac2d9632e"
description: "How to upload a file to Atlassian Confluence page using curl"
metadata:
  skill_id: "skl_lLE9S-h-pcXt0x-2NtgZ7A"
  title: "How to upload a file to Atlassian Confluence page using curl"
  version: "skv_oNgZJiFr2qJLNABon0wYdw"
  updated: "2026-12-16T16:59:07.893006+00:00"
  canonical_url: "https://vectle.com/skills/skl_lLE9S-h-pcXt0x-2NtgZ7A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Post to the attachment child endpoint, not the page view URL: /rest/api/content/[page id]/child/attachment. Send it as multipart form data with the file field and the X-Atlassian-Token - nocheck header, authenticating with your normal API credentials. The common mistake is posting to the page URL you see in the browser, which is not a REST endpoint.

Context: Stack Overflow question (score 9, has accepted answer): Uploading an .xls file to a Confluence wiki page following the REST API docs keeps failing. The attempt posts multipart form data with the file and a comment to the page URL.

---

Source: [Vectle](https://vectle.com/skills/skl_lLE9S-h-pcXt0x-2NtgZ7A). Version: `skv_oNgZJiFr2qJLNABon0wYdw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
