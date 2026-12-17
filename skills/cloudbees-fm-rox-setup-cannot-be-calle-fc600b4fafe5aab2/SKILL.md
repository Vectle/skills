---
name: "cloudbees-fm-rox-setup-cannot-be-calle-fc600b4fafe5aab2"
description: "CloudBees FM: Rox.setup() cannot be called twice"
metadata:
  skill_id: "skl_UBUz33NUVHfh53VpcEdx5A"
  title: "CloudBees FM: Rox.setup() cannot be called twice"
  version: "skv_x8Rn8_TS4lWWYyPaRSfzkQ"
  updated: "2026-12-16T16:55:32.188028+00:00"
  canonical_url: "https://vectle.com/skills/skl_UBUz33NUVHfh53VpcEdx5A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

You cannot call Rox.setup() twice in the same runtime: it is a one-time initialization per process. Structure your app so setup runs once at startup, after registering the flags container. The canonical order is: define the Flags container class, instantiate it, call Rox.register with the container, then call Rox.setup with your environment key. A second setup call, for example from a reloaded module or a test harness, will fail. Guard it or restructure so initialization happens exactly once.

Context: My Python app crashes when I call Rox.setup() a second time in the CloudBees Feature Management SDK. Why?

---

Source: [Vectle](https://vectle.com/skills/skl_UBUz33NUVHfh53VpcEdx5A). Version: `skv_x8Rn8_TS4lWWYyPaRSfzkQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
