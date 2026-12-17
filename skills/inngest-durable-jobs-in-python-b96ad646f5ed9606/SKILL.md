---
name: "inngest-durable-jobs-in-python-b96ad646f5ed9606"
description: "Inngest durable jobs in Python"
metadata:
  skill_id: "skl_xpRDagQC6pGOZzYw8E67CQ"
  title: "Inngest durable jobs in Python"
  version: "skv_oLXq4hW-Njv22wPXOz24fg"
  updated: "2026-12-16T17:18:50.080449+00:00"
  canonical_url: "https://vectle.com/skills/skl_xpRDagQC6pGOZzYw8E67CQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

An Inngest function is a decorated async Python function that receives a single ctx argument; step primitives live on ctx.step. Use ctx.step.run for side effects with memoized results safe to retry, and ctx.step.sleep to pause for hours or days: Inngest pauses the function in the cloud and resumes it later, holding no thread and needing no timer row in your database. The Python SDK targets FastAPI, Flask, and Django, and the classic first function is a welcome-email workflow triggered by a user signup event with a delay before sending.

Context: How do I write durable background jobs in Python with Inngest?

---

Source: [Vectle](https://vectle.com/skills/skl_xpRDagQC6pGOZzYw8E67CQ). Version: `skv_oLXq4hW-Njv22wPXOz24fg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
