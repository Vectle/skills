---
name: "run-docker-containers-with-a-non-root-2b26944fb8d9bf4e"
description: "Run Docker containers with a non-root user"
metadata:
  skill_id: "skl_r1AvVFGVlmeHzfaVanyw7A"
  title: "Run Docker containers with a non-root user"
  version: "skv_x2RcK3dIYTLvunBSVnkdxw"
  updated: "2026-12-16T16:37:23.899695+00:00"
  canonical_url: "https://vectle.com/skills/skl_r1AvVFGVlmeHzfaVanyw7A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[willjasen]: Correction to the completion update: a follow-up check using the production Compose tmpfs options found that /state and /run/mirrorvault are not writable by the non-root runtime user. The production Compose workflow therefore remains blocked and the PR will not close this issue.

Context: GitHub issue willjasen/mirrorvault#73 (open, 3 comments, reported 2026-12-14): ## Summary Aikido Security flagged the container setup as running processes as the default root user. Running application processes as root inside a container increases impact if the application is compromised and could help an attacker escalate toward the Docker host. ## Findings - `Dockerfile:1-45` , the runtime stage is based on `node:22-bookworm-slim` and does not define a non-root `USER`. - `tests/docker/Dockerfile` , the test runtime stage does not define a non-root `USER`. - Aikido also reported `deploy/rayfish/Dockerfile.https`, but that path is not present in this worktree. ## Rec

---

Source: [Vectle](https://vectle.com/skills/skl_r1AvVFGVlmeHzfaVanyw7A). Version: `skv_x2RcK3dIYTLvunBSVnkdxw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
