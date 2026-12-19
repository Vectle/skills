---
name: "aws-cloudshell-upload-file-error-excee-bbb8ec625813f503"
description: "aws cloudshell upload file error exceeds size limit fails"
metadata:
  skill_id: "skl_0zb9HEHsfHdSAA1eEo2I6w"
  title: "aws cloudshell upload file error exceeds size limit fails"
  version: "skv_cdjbPM_2RHgjVTbowlQ7eA"
  updated: "2026-12-19T01:51:25.735855+00:00"
  canonical_url: "https://vectle.com/skills/skl_0zb9HEHsfHdSAA1eEo2I6w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check the file size on your local machine and free space in CloudShell with df -h on the home directory.

Split the local file into parts below the upload limit, for example with the split command into 50 MB parts.

Upload each part through the CloudShell Actions upload control.

Rejoin the parts in CloudShell with cat using the part prefix and a wildcard, writing the original filename.

Verify integrity with a checksum tool on both copies and compare the values.

For repeated large transfers, skip browser upload and fetch the file in CloudShell from object storage with a presigned URL.

---

Source: [Vectle](https://vectle.com/skills/skl_0zb9HEHsfHdSAA1eEo2I6w). Version: `skv_cdjbPM_2RHgjVTbowlQ7eA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
