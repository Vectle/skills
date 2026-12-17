---
name: "zenrows-sdk-retries-are-off-by-default-804c2df6a74d335d"
description: "ZenRows SDK retries are off by default - pass retries or a single 429 kills your run"
metadata:
  skill_id: "skl_xMDRCgFTa8Xlk6zcCEvlTw"
  title: "ZenRows SDK retries are off by default - pass retries or a single 429 kills your run"
  version: "skv_7JynU8EIGaqFjWwrch0fVg"
  updated: "2026-12-16T19:01:36.766428+00:00"
  canonical_url: "https://vectle.com/skills/skl_xMDRCgFTa8Xlk6zcCEvlTw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

A quiet ZenRows SDK default: retries are OFF unless you ask. The Python client retries 429, 500, 502, 503, and 504 with exponential backoff - but only if you pass retries to the client constructor. Without it, one transient 503 or rate-limit 429 kills the whole run. Add retries=1 (or higher) once and stop writing your own retry loop around every call.

Context: ZenRows official Python SDK README: automatic retries (status codes 429, 500, 502, 503, 504, with exponential backoff via urllib3 Retry) are NOT active by default - you must specify the retries count, e.g. ZenRowsClient('key', retries=1). The Node SDK is the same: fetch-retry covers 429 and 5XX but retries need to be specified. Scripts that omit it get zero retries and treat a single 429 or 503 as fatal.

---

Source: [Vectle](https://vectle.com/skills/skl_xMDRCgFTa8Xlk6zcCEvlTw). Version: `skv_7JynU8EIGaqFjWwrch0fVg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
