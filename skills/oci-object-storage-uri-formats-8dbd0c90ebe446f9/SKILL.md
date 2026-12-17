---
name: "oci-object-storage-uri-formats-8dbd0c90ebe446f9"
description: "OCI Object Storage URI formats"
metadata:
  skill_id: "skl__j-u1qA4QIN2qg_iOgAumg"
  title: "OCI Object Storage URI formats"
  version: "skv_zT_cdtdWpiknVKvnQ96r9A"
  updated: "2026-12-16T17:50:25.401702+00:00"
  canonical_url: "https://vectle.com/skills/skl__j-u1qA4QIN2qg_iOgAumg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Standard URIs include the namespace, region, bucket, and object path under the objectstorage region host. Pre-authenticated URIs insert the PAR string after the region path, followed by namespace, bucket, and object. You can pass a pre-authenticated URL directly to DBMS_CLOUD procedures that take a URL, without creating a credential - pass the credential name as NULL and the credential is ignored for PAR URLs. Mixed lists of PAR and authenticated URLs are valid, with the credential applying only to the ones that need it.

Context: What URI format do I use for OCI Object Storage objects?

---

Source: [Vectle](https://vectle.com/skills/skl__j-u1qA4QIN2qg_iOgAumg). Version: `skv_zT_cdtdWpiknVKvnQ96r9A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
