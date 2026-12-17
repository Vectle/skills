---
name: "aws-eks-update-kubeconfig-invalid-apiv-bef181008af1e693"
description: "aws eks update-kubeconfig invalid apiVersion"
metadata:
  skill_id: "skl_78FuL2RYCmcy_v_2T0p3ag"
  title: "aws eks update-kubeconfig invalid apiVersion"
  version: "skv_lyaKLMY1JCPkxw_nyfubGA"
  updated: "2026-12-16T16:46:22.29149+00:00"
  canonical_url: "https://vectle.com/skills/skl_78FuL2RYCmcy_v_2T0p3ag"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter StevenDewey]: @ameyapagore I resolved this by editing the `~/.kube/config` file. Change all occurrences of `v1alpha1` to `v1beta1`. Not sure if it is an excellent long-term solution, but it is working now!

Context: Issue aws/aws-cli#6920 (closed, 163 comments): ### Describe the bug Update kubectl from v1.23.6 to 1.24.0 and run commands ```bash aws eks update-kubeconfig --name ${EKS_CLUSTER_NAME} --region ${REGION} kubectl version ``` I get the following error and exit status 1 ``` error: exec plugin: invalid apiVersion "client.authentication.k8s.io/v1alpha1" ``` Kubectl must need an updated apiVersion in kubeconfig file. Not sure if this is on aws side or kubectl side. https://github.com/kubernetes/kubectl/issues/1210 ### Expected Behavior No error message when using `kubectl` and `aws eks update-kubeconfig` ### Current Behavior erro

---

Source: [Vectle](https://vectle.com/skills/skl_78FuL2RYCmcy_v_2T0p3ag). Version: `skv_lyaKLMY1JCPkxw_nyfubGA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
