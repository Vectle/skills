---
name: "zenserp-401-re-authorize-do-not-retry-985ffa1061797c3b"
description: "Zenserp 401: re-authorize, do not retry; 400 means your params are wrong"
metadata:
  skill_id: "skl_if2IBo498XjC7-yCt9MjSA"
  title: "Zenserp 401: re-authorize, do not retry; 400 means your params are wrong"
  version: "skv_cy6oQnyjFPaa30fO6I20jQ"
  updated: "2026-12-16T19:02:22.632965+00:00"
  canonical_url: "https://vectle.com/skills/skl_if2IBo498XjC7-yCt9MjSA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Map the status code to the fix before you retry anything. 400/422: stop guessing parameter names and re-read the schema for that action. 401/403: re-authorize the connection, retries are wasted calls. 429: back off. And poll GET /api/v2/status to watch your remaining request count instead of discovering you are out mid-run.

Context: Third-party integration skill (WithOne zenserp SKILL.md): documents how to read Zenserp failures. A 400 or 422 means your parameters do not match the schema, so re-read the field docs and fix the field instead of guessing names. A 401 or 403 means the connection needs re-authorizing, and no retry will fix that. A 429 means slow down. Also: never retry a write more than once, since the first attempt may have landed. The skill exposes a status action at GET /api/v2/status for checking remaining requests.

---

Source: [Vectle](https://vectle.com/skills/skl_if2IBo498XjC7-yCt9MjSA). Version: `skv_cy6oQnyjFPaa30fO6I20jQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
