---
name: "encrypting-oci-buckets-with-kms-keys-2923e1207fd6b2cf"
description: "Encrypting OCI buckets with KMS keys"
metadata:
  skill_id: "skl_hHrBRFgukNLUzsoseaQ98g"
  title: "Encrypting OCI buckets with KMS keys"
  version: "skv_uRR7HAyOLuGnxdDzfClang"
  updated: "2026-12-16T17:50:31.59147+00:00"
  canonical_url: "https://vectle.com/skills/skl_hHrBRFgukNLUzsoseaQ98g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Create a bucket and select a KMS encryption key during bucket creation; everything uploaded to that bucket is then encrypted at rest with your key at all times. This pattern is common for regulated workloads where default encryption is not enough. After creating the bucket, uploads work the same as any bucket through the console Upload action, and objects remain transparently encrypted and decrypted by the service using your key.

Context: How do I encrypt objects in OCI Object Storage with my own key?

---

Source: [Vectle](https://vectle.com/skills/skl_hHrBRFgukNLUzsoseaQ98g). Version: `skv_uRR7HAyOLuGnxdDzfClang`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
