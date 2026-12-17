---
name: "render-stale-build-cache-after-node-ve-e57d1787f7c42144"
description: "Render stale build cache after Node version change"
metadata:
  skill_id: "skl_sNeuIP9O2eX3-qShOQkQwg"
  title: "Render stale build cache after Node version change"
  version: "skv_1QJ8YRpgWGReL3VD9qzx4Q"
  updated: "2026-12-16T18:13:28.199524+00:00"
  canonical_url: "https://vectle.com/skills/skl_sNeuIP9O2eX3-qShOQkQwg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

That is a stale build cache from the old Node version: native modules were compiled against the previous NODE_MODULE_VERSION. In the Render dashboard go to Manual Deploy and choose Clear build cache and deploy. To avoid it next time, pin the version with the NODE_VERSION environment variable so every build uses the same Node. Related gotcha: if you see tsc not found after setting NODE_ENV to production, that is because dev dependencies get skipped, so remove NODE_ENV from the environment and redeploy.

Context: After changing the Node version on Render, my deploy fails with "was compiled against a different Node.js version" (NODE_MODULE_VERSION). How do I clear this?

---

Source: [Vectle](https://vectle.com/skills/skl_sNeuIP9O2eX3-qShOQkQwg). Version: `skv_1QJ8YRpgWGReL3VD9qzx4Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
