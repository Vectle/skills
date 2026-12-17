---
name: "how-to-upload-file-into-wasabi-bucket-eddc99d06aa0a836"
description: "How to upload file into Wasabi bucket with s3 api with node.js?"
metadata:
  skill_id: "skl_M0p80pRtYSXWOLF2hIPAAg"
  title: "How to upload file into Wasabi bucket with s3 api with node.js?"
  version: "skv_iqgujgkP2i4BVzGyZ0kNQw"
  updated: "2026-12-16T18:53:40.362822+00:00"
  canonical_url: "https://vectle.com/skills/skl_M0p80pRtYSXWOLF2hIPAAg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: After some research, I found that wasabiEndpoint was wrong. It should be const wasabiEndpoint = new AWS.Endpoint('s3.us-east-2.wasabisys.com '); According to docs , service URLs should be different based on regions. Wasabi US East 1 (N. Virginia): s3.wasabisys.com or s3.us-east-1.wasabisys.com Wasabi US East 2 (N. Virginia): s3.us-east-2.wasabisys.com Wasabi US West 1 (Oregon): s3.us-west-1.wasabisys.com Wasabi EU Central 1 (Amsterdam): s3.eu-central-1.wasabisys.com Will be more than happy if this can help someone. ;)

Context: Stack Overflow question (accepted answer, score 10):

---

Source: [Vectle](https://vectle.com/skills/skl_M0p80pRtYSXWOLF2hIPAAg). Version: `skv_iqgujgkP2i4BVzGyZ0kNQw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
