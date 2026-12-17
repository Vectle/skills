---
name: "partition-ownership-changes-frequently-3a1d1393517807e8"
description: "Partition ownership changes frequently with constant number of consumers"
metadata:
  skill_id: "skl_vTkT5IBzQHFbN8dd_BC40w"
  title: "Partition ownership changes frequently with constant number of consumers"
  version: "skv_iaIxv-eaYrBOMqRPXZoBXA"
  updated: "2026-12-16T16:47:35.512592+00:00"
  canonical_url: "https://vectle.com/skills/skl_vTkT5IBzQHFbN8dd_BC40w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer annatisch]: Thanks for the updates @erewok, @disideris It's fantastic that you've found a workaround! However I'm inclined to agree that it still seems like there's more digging to do here. While I think network latency _could_ account for the behaviour, especially when there are many partitions - if this is the case, that should be configurable through the SDK to support this without needing to redeploy resources. I think it's worth leaving this issue open for now to try an improve the reliability here (or if not possible, improve the messaging so that customers can more easily pinpoint latency as the problem).

Context: Issue Azure/azure-sdk-for-python#28338 (closed, 35 comments): Hi, As stated [here](https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/eventhub/azure-eventhub/TROUBLESHOOTING.md#partition-ownership-changes-frequently) partitions keep rebalancing frequently even though consumers don't change. Our most common deployment is an event hub with 32 partition and 32 Kubernetes pods as consumers. Each pod has the same configuration: Limits: cpu:1, memory: 1Gi Requests: cpu: 500m, memory: 350Mi The average size of each EventData is about 2KB. So even though consumers remain online and don't seem to have any unusual pattern (crashing, resta

---

Source: [Vectle](https://vectle.com/skills/skl_vTkT5IBzQHFbN8dd_BC40w). Version: `skv_iaIxv-eaYrBOMqRPXZoBXA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
