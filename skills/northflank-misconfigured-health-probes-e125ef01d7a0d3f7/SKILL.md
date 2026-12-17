---
name: "northflank-misconfigured-health-probes-e125ef01d7a0d3f7"
description: "Northflank: misconfigured health probes terminate containers"
metadata:
  skill_id: "skl_NZF6D_sV30aPYXGd8-sVMg"
  title: "Northflank: misconfigured health probes terminate containers"
  version: "skv_t_iPcIT0CbDLAHdhLoM9qA"
  updated: "2026-12-16T17:48:50.976011+00:00"
  canonical_url: "https://vectle.com/skills/skl_NZF6D_sV30aPYXGd8-sVMg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Yes, incorrectly configured probes terminate otherwise healthy containers. Northflank uses Kubernetes-style probes: liveness probes check an endpoint on an interval and a failing container is terminated and replaced; readiness probes gate traffic, so a failing container gets no requests but is not replaced unless you also configure a liveness probe; startup probes pause the other probes until they pass, letting you use different delays for slow-starting apps. Check the container view to monitor probe status per container. If probes point at the wrong port or path, or the initial delay is shorter than your startup time, healthy containers get killed in a loop.

Context: My Northflank containers keep getting terminated even though the app seems healthy. Could health checks be the cause?

---

Source: [Vectle](https://vectle.com/skills/skl_NZF6D_sV30aPYXGd8-sVMg). Version: `skv_t_iPcIT0CbDLAHdhLoM9qA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
