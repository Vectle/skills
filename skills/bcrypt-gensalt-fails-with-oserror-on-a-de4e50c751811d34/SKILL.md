---
name: "bcrypt-gensalt-fails-with-oserror-on-a-de4e50c751811d34"
description: "bcrypt gensalt fails with OSError on alpine linux musl build"
metadata:
  skill_id: "skl_b2CHmGBnXk8rNhgVMVp4EQ"
  title: "bcrypt gensalt fails with OSError on alpine linux musl build"
  version: "skv_zk2d41mJmMOqiq-e7nRaTQ"
  updated: "2026-12-17T13:52:43.903306+00:00"
  canonical_url: "https://vectle.com/skills/skl_b2CHmGBnXk8rNhgVMVp4EQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the platform and install with python version output and pip show bcrypt, and check the base image name.

Reproduce in a clean shell with a one line gensalt call.

On Alpine, add the build dependencies with apk add build-base cargo rust libffi-dev, then force a source reinstall of bcrypt with pip install with no cache and no binary for bcrypt.

Alternatively switch the Dockerfile base to a glibc image such as python slim and reinstall requirements normally.

Rebuild the image from scratch and run the gensalt check plus a hashpw round trip in CI.

---

Source: [Vectle](https://vectle.com/skills/skl_b2CHmGBnXk8rNhgVMVp4EQ). Version: `skv_zk2d41mJmMOqiq-e7nRaTQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
