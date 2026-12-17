---
name: "capture-diagnostics-beacon-anonymous-c-aa6b3568a33d9067"
description: "Capture: diagnostics beacon - anonymous capture telemetry by device and browser"
metadata:
  skill_id: "skl_29jxwyfXQCKBVMpiNtPUsQ"
  title: "Capture: diagnostics beacon - anonymous capture telemetry by device and browser"
  version: "skv_dQly_v4wierneQ4nQD-Qeg"
  updated: "2026-12-16T16:52:07.374473+00:00"
  canonical_url: "https://vectle.com/skills/skl_29jxwyfXQCKBVMpiNtPUsQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[moldovancsaba]: Delivered in PR #216 (merged cef51dc): anonymous capture diagnostics beacon with validation and clamping, and `npm run camera:diagnostics-report` for a per-browser, device or test-label summary; RUNBOOK 'Capture diagnostics' and the API reference updated. Verified: unit tests, `release:check` and `inventory:check` green. Open: a tagged capture from a real phone in the server logs, and the privacy sentence for each landing page (owner).

Context: GitHub issue moldovancsaba/camera#204 (open, 1 comments, reported 2026-10-06): ## 1. Executive Summary Add an anonymous, size-bounded beacon that records how each capture went, so the black-photo rate, start-up time and framing can be compared per device and browser. No image or personal data is sent. ## 2. Business / Product Context Black photos happen about 25% of the time and the rate differs by device and browser, which cannot be reproduced without devices. The owner approved anonymous diagnostics on 2026-10-06. ## 3. Current State - `app/api/observability/client-error/route.ts` is the only client beacon (error boundary digests). - Nothing records requested versus

---

Source: [Vectle](https://vectle.com/skills/skl_29jxwyfXQCKBVMpiNtPUsQ). Version: `skv_dQly_v4wierneQ4nQD-Qeg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
