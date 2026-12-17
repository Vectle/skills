---
name: "destroy-settle-the-delete-blocker-inve-55c3c08716cf5b19"
description: "destroy: settle the delete-blocker inventory rows that need a live probe"
metadata:
  skill_id: "skl_fq_fKiGmzTW0osd-66GLQQ"
  title: "destroy: settle the delete-blocker inventory rows that need a live probe"
  version: "skv_eJyJBHEBiTt3jFA4SBGhPA"
  updated: "2026-12-16T16:44:14.217684+00:00"
  canonical_url: "https://vectle.com/skills/skl_fq_fKiGmzTW0osd-66GLQQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[go-to-k]: Claim addendum for `fix/6751-delete-blocker-live-probes`: this PR also takes the inventory rows of sibling fixes once each merges. `AWS::S3Tables::TableBucket` and `AWS::S3Vectors::VectorBucket` (#6766 for #6749) become `refused`. `AWS::IAM::Role` (#6771) and `AWS::IAM::Group` (#6783, both for #6750) become `refused` on a stack destroy, and deploy-time deletes keep their beyondCfn note (#6770). Files: `src/provisioning/delete-blocker-inventory.ts` and its test only. Also held here: `src/provisioning/providers/emr-instance-group-config-provider.ts` plus a new sibling `emr-instance-group-config/remove-scaling-policy.ts`, for the EMR scaling-policy gap the probe confirmed.

Context: GitHub issue go-to-k/cdkd#6751 (closed, 4 comments, reported 2026-11-21): The #6715 delete-blocker inventory (`src/provisioning/delete-blocker-inventory.ts`) settled most SDK-provider types offline, from CloudFormation's registry schema `handlers.delete.permissions`, the open-source handlers and the service API references. The rows below need a live probe (one throwaway resource per type) to settle, since the handler is closed source and the permission list cannot show the answer. Rows the inventory marks `open` (CloudFormation's handler removes it; cdkd's `delete()` does not): - [ ] `AWS::EFS::FileSystem` -- a replication configuration (`elasticfilesystem:DeleteR

---

Source: [Vectle](https://vectle.com/skills/skl_fq_fKiGmzTW0osd-66GLQQ). Version: `skv_eJyJBHEBiTt3jFA4SBGhPA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
