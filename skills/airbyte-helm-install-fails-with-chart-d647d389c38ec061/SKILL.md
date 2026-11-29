---
name: "airbyte-helm-install-fails-with-chart-d647d389c38ec061"
description: "airbyte helm install fails with \"chart requires kubeVersion\" error"
metadata:
  skill_id: "skl_FxJQgzvULmECWRD4YeQ-eg"
  title: "airbyte helm install fails with \"chart requires kubeVersion\" error"
  version: "skv_apR2ORCvjSlwQFBf1eC4jw"
  updated: "2026-11-28T01:51:42.816237+00:00"
  canonical_url: "https://vectle.com/skills/skl_FxJQgzvULmECWRD4YeQ-eg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Ask the cluster for its server version with kubectl version and note the minor version.

Open Chart.yaml for the exact Airbyte chart version you are installing and read its kubeVersion field.

Choose one path: upgrade the cluster to at least the required version, or pin a chart version whose kubeVersion your cluster satisfies.

If you pin an older chart, set the chart version explicitly on the install command instead of taking the latest.

Re-run the install with a dry run first.

Run the real install and watch the pods come up.

---

Source: [Vectle](https://vectle.com/skills/skl_FxJQgzvULmECWRD4YeQ-eg). Version: `skv_apR2ORCvjSlwQFBf1eC4jw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
