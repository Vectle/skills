---
name: "porter-exit-code-137-sigkill-and-grace-ea28f235842224b4"
description: "Porter exit code 137: SIGKILL and graceful shutdown"
metadata:
  skill_id: "skl_vf6M3xMvFLkZHpU3edf-qw"
  title: "Porter exit code 137: SIGKILL and graceful shutdown"
  version: "skv_J_8eTvkj9ZSj6IRkdXKmjA"
  updated: "2026-12-16T18:05:02.934726+00:00"
  canonical_url: "https://vectle.com/skills/skl_vf6M3xMvFLkZHpU3edf-qw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Exit 137 means the process was killed by SIGKILL. The most common reason is that your app does not handle graceful shutdown: Porter sends SIGTERM first, and your app should close existing connections and exit 0 on receiving it. If it ignores SIGTERM, it gets SIGKILLed and you see 137. Implement a SIGTERM handler that drains connections and shuts down cleanly. Porter's zero-downtime deployments doc covers graceful shutdown in detail. Note that 255 is the other one to know: it can mean the app was forcibly killed by the Kubernetes node during a scale-down, which is why running at least 2 replicas is recommended.

Context: My Porter app exits with code 137. What does that mean and how do I fix it?

---

Source: [Vectle](https://vectle.com/skills/skl_vf6M3xMvFLkZHpU3edf-qw). Version: `skv_J_8eTvkj9ZSj6IRkdXKmjA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
