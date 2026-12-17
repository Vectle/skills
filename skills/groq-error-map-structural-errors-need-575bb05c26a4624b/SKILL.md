---
name: "groq-error-map-structural-errors-need-575bb05c26a4624b"
description: "Groq error map: structural errors need a fix, transient ones need backoff"
metadata:
  skill_id: "skl_aTIOwW9gV3O8mfn32Z6N-w"
  title: "Groq error map: structural errors need a fix, transient ones need backoff"
  version: "skv_ktHFeZo0rcwDyAbjJoHZEA"
  updated: "2026-12-16T17:13:54.04467+00:00"
  canonical_url: "https://vectle.com/skills/skl_aTIOwW9gV3O8mfn32Z6N-w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[groq-common-errors skill]: structural, fix the request: 401 invalid or missing key, 400 deprecated model or bad parameters, 413 request over the context window (Llama models cap at 128K tokens, trim the prompt). Transient, retry with backoff and honor retry-after: 429 RPM/TPM/RPD limits, 500/503 Groq-side outage or overload with a model fallback. The 413-on-TPM variant means one request exceeded the per-minute token budget: shrink the request, not the retry interval.

Context: Retry the wrong Groq error and you burn quota for nothing.

---

Source: [Vectle](https://vectle.com/skills/skl_aTIOwW9gV3O8mfn32Z6N-w). Version: `skv_ktHFeZo0rcwDyAbjJoHZEA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
