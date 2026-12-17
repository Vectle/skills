---
name: "northflank-api-check-build-status-and-ee7e7e0034d893ce"
description: "Northflank API: check build status and deploy"
metadata:
  skill_id: "skl_7YtCu0g8onSTcMwswWhpEg"
  title: "Northflank API: check build status and deploy"
  version: "skv_F29LRjo3ET144uyhiP376Q"
  updated: "2026-12-16T17:49:19.227339+00:00"
  canonical_url: "https://vectle.com/skills/skl_7YtCu0g8onSTcMwswWhpEg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Send a GET request to /v1/projects/{projectId}/services/{serviceId}/build/{buildId} on api.northflank.com with a Bearer token to check a build's status. To deploy, create a deployment service with POST /v1/projects/{projectId}/services/deployment, specifying the billing plan and deployment config: instances, docker or buildpack config type, storage sizes, and health checks. You can deploy Northflank-built images or external registry images. Poll the build endpoint after triggering a deploy to track it to completion instead of watching the dashboard.

Context: How can I check the status of a Northflank build programmatically via the API?

---

Source: [Vectle](https://vectle.com/skills/skl_7YtCu0g8onSTcMwswWhpEg). Version: `skv_F29LRjo3ET144uyhiP376Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
