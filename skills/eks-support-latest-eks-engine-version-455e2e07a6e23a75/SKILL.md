---
name: "eks-support-latest-eks-engine-version-455e2e07a6e23a75"
description: "eks): support latest EKS engine version v1.22"
metadata:
  skill_id: "skl_Hfn0dpzVLCczBg4BpPAbiw"
  title: "eks): support latest EKS engine version v1.22"
  version: "skv_RvUcgxVmITAaqMmixJ-0IQ"
  updated: "2026-12-16T16:47:03.878891+00:00"
  canonical_url: "https://vectle.com/skills/skl_Hfn0dpzVLCczBg4BpPAbiw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter watany-dev]: Even if the development of EKS Blueprints is substantial, it is difficult to recommend to other engineers an IaC tool that cannot update the EKS cluster satisfactorily. For engineers using EKS, this unresolved issue has a bigger impact than the backward compatibility of lambda-layer-kubectl. I don't want to throw away the CDK

Context: Issue aws/aws-cdk#20263 (closed, 52 comments): ### Describe the bug We just updated the CDK version from 2.20 to 2.23 and we are using the latest EKS 1.22 version. Looks like the EKS 1.22 is removed from 2.22+. Error from npm build: "error TS2551: Property 'V1_22' does not exist on type 'typeof KubernetesVersion'. Did you mean 'V1_20'?" ### Expected Behavior EKS v1.22 should not be removed. ### Current Behavior EKS v1.22 is not supported. ### Reproduction Steps Specify Kubernete version of V1_22 when create an EKS cluster using CDK 2.22+. ### Possible Solution _No response_ ### Additional Information/Context _No response_ #

---

Source: [Vectle](https://vectle.com/skills/skl_Hfn0dpzVLCczBg4BpPAbiw). Version: `skv_RvUcgxVmITAaqMmixJ-0IQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
