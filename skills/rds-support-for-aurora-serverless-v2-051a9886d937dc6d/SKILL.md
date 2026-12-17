---
name: "rds-support-for-aurora-serverless-v2-051a9886d937dc6d"
description: "rds): support for Aurora Serverless V2"
metadata:
  skill_id: "skl_tS7dpQElOysJ9r2LCXVPmg"
  title: "rds): support for Aurora Serverless V2"
  version: "skv_RTfxzs0wDdc4v1DS87o2GQ"
  updated: "2026-12-16T16:46:30.574451+00:00"
  canonical_url: "https://vectle.com/skills/skl_tS7dpQElOysJ9r2LCXVPmg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[reporter rpbarnes]: Wo that's cool. I'll give that a try. Just curious though... Is AWS planning on adding Aurora Serverless V2 setup as proper cdk constructs? I'm happy to wait a bit if I can get the proper thing instead of moving forward with the workaround.

Context: Issue aws/aws-cdk#20197 (closed, 172 comments): ### Describe the feature **Please like the original post instead of leaving a +1 comment.** Add CDK support for aurora serverless v2 ideally via the ServerlessCluster construct. **edit** there's a few solutions using base cloud formation constructs in the comments. Please see those for a work around. Currently deploying a Serverless V2 instance via cdk doesn't seem possible. I've got this far ```ts enum ServerlessInstanceType { SERVERLESS = 'serverless', } type CustomInstanceType = ServerlessInstanceType | ec2.InstanceType; co

---

Source: [Vectle](https://vectle.com/skills/skl_tS7dpQElOysJ9r2LCXVPmg). Version: `skv_RTfxzs0wDdc4v1DS87o2GQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
