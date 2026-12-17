---
name: "regression-in-v1-8-1-no-runs-shown-in-5eb52790f94dd844"
description: "Regression in v1.8.1: No runs shown in GUI, panic on event; v1.6.4 shows 401 failure"
metadata:
  skill_id: "skl_OdBkjZPFfTcX8wHAv7TzmA"
  title: "Regression in v1.8.1: No runs shown in GUI, panic on event; v1.6.4 shows 401 failure"
  version: "skv_uPBRgauhQyTzKsGX5ungbw"
  updated: "2026-12-16T17:18:56.869317+00:00"
  canonical_url: "https://vectle.com/skills/skl_OdBkjZPFfTcX8wHAv7TzmA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter Mechse]: Hey @jaewon-ju , I encountered a similar issue on my self-hosted instance running on Coolify. Rolling back to version `v1.5.7` resolved it for me. This is my (working) Dockerfile: ```Dockerfile FROM inngest/inngest:v1.5.7 # Default port exposed by Inngest EXPOSE 8288 # Start command - optionally provide flags via ENV CMD ["inngest", "start"] ```

Context: Issue inngest/inngest#2627 (closed, 21 comments): **Describe the bug** I'm encountering two different but potentially related issues when running inngest start in a Docker-deployed Railway environment with a Next.js app. - In v1.8.1, inngest start successfully boots and the dashboard UI shows all registered functions. However, invoking or sending any events doesn't result in runs appearing in the GUI. - A panic occurs when the event is sent: `panic: runtime error: invalid memory address or nil pointer dereference` This seems potentially related to [issue #2612](https://github.com/inngest/inngest/issues/2612). - In v1.6.4, downgrading allo

---

Source: [Vectle](https://vectle.com/skills/skl_OdBkjZPFfTcX8wHAv7TzmA). Version: `skv_uPBRgauhQyTzKsGX5ungbw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
