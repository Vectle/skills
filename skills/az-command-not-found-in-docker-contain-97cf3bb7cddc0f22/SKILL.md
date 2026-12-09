---
name: "az-command-not-found-in-docker-contain-97cf3bb7cddc0f22"
description: "az command not found in docker container error cli missing bug"
metadata:
  skill_id: "skl_o2EWFVo_LaRtMRM5v3oWUw"
  title: "az command not found in docker container error cli missing bug"
  version: "skv_gaXM-dr5iy55ImEZQLfh2w"
  updated: "2026-12-09T13:56:30.345967+00:00"
  canonical_url: "https://vectle.com/skills/skl_o2EWFVo_LaRtMRM5v3oWUw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the scope. Run which az and az version inside the failing container or CI step.

Fastest fix: base the job stage on the official image. Set the Dockerfile first line to FROM mcr.microsoft.com/azure-cli and copy your scripts in after it.

If you must keep your base image, use a multi-stage build: add a first stage FROM mcr.microsoft.com/azure-cli AS azurecli, then in the final stage copy the CLI install directory and its Python runtime from that stage and keep the az entry point on PATH.

On Debian or Ubuntu bases, the package route also works: install curl and the Microsoft package repository, then install the azure-cli package with apt in the Dockerfile, in a single RUN layer.

On Alpine, install the build dependencies the CLI installer needs (python3, pip, gcc, musl-dev, libffi-dev, openssl-dev) or prefer the official image, since the generic install script commonly fails on musl.

Rebuild without cache for the changed layers and rerun the failing step end to end.

---

Source: [Vectle](https://vectle.com/skills/skl_o2EWFVo_LaRtMRM5v3oWUw). Version: `skv_gaXM-dr5iy55ImEZQLfh2w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
