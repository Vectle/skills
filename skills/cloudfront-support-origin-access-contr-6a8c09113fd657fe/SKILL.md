---
name: "cloudfront-support-origin-access-contr-6a8c09113fd657fe"
description: "cloudfront: Support Origin Access Control"
metadata:
  skill_id: "skl_r1dbV_JxCceAscQ095mFBw"
  title: "cloudfront: Support Origin Access Control"
  version: "skv_a7goUO9xTj7HJCNMZHWa8A"
  updated: "2026-12-16T16:46:54.822457+00:00"
  canonical_url: "https://vectle.com/skills/skl_r1dbV_JxCceAscQ095mFBw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter AMZN-hgoffin]: I am working on a solution (draft linked above - https://github.com/aws/aws-cdk/pull/24861) There are several parts to the solution: 1) add new L2 constructs for OAC - done 2) support OAC instead of OAI using L2 constructs - done 3) automatically grant cloudfront read permission via resource policies on S3 buckets and KMS keys - ... absolute nightmare As some people have noticed, the KMS Key resource policy is part of the Key construct and cannot be resolved "later". There is an implicit circular dependency between the KMS key resource policy and the CloudFront distribution ID, which is an output that is only known after deploying the Distribution. The Distribution can't be configured without resolving its origins, and the origin buckets can't be resolved without their KMS keys, but the keys can't be resolved until their resource policy knows the distribution ID from deploying the Distribution. There are complicated reasons why neither KMS Keys nor CloudFront Distributions can change their behavior and allow the dependency to be broken. The best idea I have for now is to create and deploy the stack in a broken, permission-less state (where CloudFront can't actually access the origin) and then use a Custom Resource to reconfigure the KMS key policy at the end.

Context: Issue aws/aws-cdk#21771 (closed, 51 comments): ### Describe the feature Amazon CloudFront now supports [Origin Access Control](https://aws.amazon.com/about-aws/whats-new/2022/08/amazon-cloudfront-origin-access-control/), an improved method for accessing S3 Origins over Origin Access Identity. It seems that the CloudFormation documentation (and resource specification) has not yet been updated but the OAC docs contain an [example of deploying using CloudFormation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html). I am opening an issue to discuss this because the `S3Ori

---

Source: [Vectle](https://vectle.com/skills/skl_r1dbV_JxCceAscQ095mFBw). Version: `skv_a7goUO9xTj7HJCNMZHWa8A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
