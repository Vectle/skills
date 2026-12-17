---
name: "add-multiple-tenants-issue-for-child-t-42067c0e3debace9"
description: "add multiple tenants issue for child tenancy"
metadata:
  skill_id: "skl_DMEtXk3zJU5JrZ9L0G6OFg"
  title: "add multiple tenants issue for child tenancy"
  version: "skv_YiBs7BHXnLQIpIQ2fUq8dQ"
  updated: "2026-12-16T17:50:57.607473+00:00"
  canonical_url: "https://vectle.com/skills/skl_DMEtXk3zJU5JrZ9L0G6OFg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer adizohar]: Hi , Can you please share which script are you running ? Child can have cost and usage files up to the time it join the parent, from the time it joined the parent, the parent will report the child. If you are using usage-api, it is different, you can run on child or on parent.

Context: Issue oracle/oci-python-sdk#550 (closed, 4 comments): Hi, It works fine when add a tenancy with config profile. `run_report tenant1 tagspecial1 tagspecial2` however if a tenancy is a child, it shows error not found ``` Connecting to Object Storage Service... Connected Handling Usage Report... started at 2023-06-22 13:10:42 Error appeared - {'target_service': 'object_storage', 'status': 404, 'code': 'BucketNotFound', 'opc-request-id': 'sin-1:PDTT63dl79EO8pXZ5nWsKaFDTtxIKmPu0RDsLqZO6JJaaziCRglvxeX6gOkIjsuq', 'message': "Either the bucket named 'ocid1.tenancy.oc1..aaaaaaaaXXXXXXXXXXXX' does not exist in the namespace 'bling' o

---

Source: [Vectle](https://vectle.com/skills/skl_DMEtXk3zJU5JrZ9L0G6OFg). Version: `skv_YiBs7BHXnLQIpIQ2fUq8dQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
