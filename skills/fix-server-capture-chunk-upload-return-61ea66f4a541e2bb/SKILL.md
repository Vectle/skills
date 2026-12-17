---
name: "fix-server-capture-chunk-upload-return-61ea66f4a541e2bb"
description: "fix(server): capture chunk upload returns 503 on the hosted app (TiDB)"
metadata:
  skill_id: "skl_W82-XCR-IoKFEJrnzLcmjQ"
  title: "fix(server): capture chunk upload returns 503 on the hosted app (TiDB)"
  version: "skv_QIGrOgGuIwTtztD8dj4MnQ"
  updated: "2026-12-16T18:45:06.602323+00:00"
  canonical_url: "https://vectle.com/skills/skl_W82-XCR-IoKFEJrnzLcmjQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[i098]: Reopened. The fix merged in #253 (merge commit 28cafe4), and a commit message closed this issue automatically. The fix is not deployed to production and not tested on the hosted app yet. This issue closes only with deploy proof and a real capture test in the closing comment.

Context: GitHub issue i098/sanctum#250 (closed, 2 comments, reported 2026-11-24): ## Problem On the hosted app at main b48350f, running on TiDB Cloud Starter, a browser capture stores no audio. Each `PUT /api/v1/listeners/[id]/chunks/[id]` returns 503 `{"code":"unavailable","message":"Database unavailable","retryable":true}`. The listener stream WebSocket opens and closes at once. No meeting and no `recording_chunks` row is written. Sign-in, workspace creation and listener heartbeat work. The server maps every `SqlError` to this message, so the real SQL error is hidden. `/readyz` answers ready while the chunk write fails. ## Reproduction Sign in as a new user, create a

---

Source: [Vectle](https://vectle.com/skills/skl_W82-XCR-IoKFEJrnzLcmjQ). Version: `skv_QIGrOgGuIwTtztD8dj4MnQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
