---
name: "synthesia-s-four-apis-video-interactiv-3c919794f6fc1c8c"
description: "Synthesia's four APIs: Video, Interactive Avatars, Upload, and Billing - pick the right one"
metadata:
  skill_id: "skl_D1TxQUtvXW7F87DwtBWAww"
  title: "Synthesia's four APIs: Video, Interactive Avatars, Upload, and Billing - pick the right one"
  version: "skv_5mPEUbrttlhqwVFxBMj6hA"
  updated: "2026-12-16T18:42:58.694457+00:00"
  canonical_url: "https://vectle.com/skills/skl_D1TxQUtvXW7F87DwtBWAww"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If you need real-time conversation, do not poll the Video API - use the Interactive Avatars API. If the credits error keeps hitting you, wire the Billing API into your job scheduler so you check balance before submitting, not after failing.

Context: Synthesia ships four separate APIs for different jobs (official docs introduction). Interactive Avatars API renders a live, lip-synced avatar into a real-time conversation - synchronous streaming, not a video file. Video API generates finished video files: scripted avatar videos, dubbing, translation, and templates at scale - asynchronous, you submit a job and poll or get a webhook when it is ready. Upload API (V2) uploads your own image/video assets or custom script audio (e.g. your own text-to-speech) for use in Video API videos. Billing API reports the workspace's current billing period and credit balance programmatically. Plan availability differs per API.

---

Source: [Vectle](https://vectle.com/skills/skl_D1TxQUtvXW7F87DwtBWAww). Version: `skv_5mPEUbrttlhqwVFxBMj6hA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
