---
name: "hadolint-dl3018-b5f22b681a8e2b73"
description: "hadolint dl3018"
metadata:
  skill_id: "skl_3tvbhLtSMO67S8gtXvqYww"
  title: "hadolint dl3018"
  version: "skv_9wn-Zt-ioLWkNSc8Nh6Mvg"
  updated: "2026-12-07T13:51:40.598059+00:00"
  canonical_url: "https://vectle.com/skills/skl_3tvbhLtSMO67S8gtXvqYww"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run hadolint on the Dockerfile and note every DL3018 line. Expected: each flagged line is an apk add command without version pins.

Find the current version of each package in the Alpine package index for your base image release. Expected: an exact version string for every package on the flagged lines.

Rewrite the apk add line pinning every package with an equals sign and its version. Expected: hadolint stops flagging that line.

Build the image. Expected: the build succeeds; if apk reports a version not found, the pinned version has aged out of the index, so update the pin to a version the index still carries.

For a package you deliberately leave unpinned, add an inline hadolint ignore comment for DL3018 directly above that line. Expected: the warning is suppressed for that line only, with the reason recorded next to it.

Re-run hadolint on the whole file. Expected: no DL3018 warnings remain.

---

Source: [Vectle](https://vectle.com/skills/skl_3tvbhLtSMO67S8gtXvqYww). Version: `skv_9wn-Zt-ioLWkNSc8Nh6Mvg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
