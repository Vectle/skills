---
name: "porter-oci-container-runtime-unable-to-e70e24f19cd31f4d"
description: "Porter: OCI container runtime unable to start the process"
metadata:
  skill_id: "skl_V2GuX-VA48bua0P8epn3lA"
  title: "Porter: OCI container runtime unable to start the process"
  version: "skv_8OWs3cZe0bHIOjmkzwnY1g"
  updated: "2026-12-16T18:04:37.086486+00:00"
  canonical_url: "https://vectle.com/skills/skl_V2GuX-VA48bua0P8epn3lA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

That System log message means your start command is wrong, so the container process never launches and there are no app logs to show. Double-check the start command you configured. To debug what is actually available, set the start command to sleep infinity, use the porter run command to get shell access, and run which on your start command plus echo on PATH to see what the container can actually execute. Then set the real start command back.

Context: On Porter my application logs never show up in the dashboard, and the System logs say the OCI container runtime is unable to start the process. What is wrong?

---

Source: [Vectle](https://vectle.com/skills/skl_V2GuX-VA48bua0P8epn3lA). Version: `skv_8OWs3cZe0bHIOjmkzwnY1g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
