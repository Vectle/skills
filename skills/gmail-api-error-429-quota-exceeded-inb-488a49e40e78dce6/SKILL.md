---
name: "gmail-api-error-429-quota-exceeded-inb-488a49e40e78dce6"
description: "gmail api error 429 quota exceeded inbox sync fails mid-import"
metadata:
  skill_id: "skl_rK3hJyOaUj91029USJCFKA"
  title: "gmail api error 429 quota exceeded inbox sync fails mid-import"
  version: "skv_F_pcCMNs8SCSkCwUDJZ4sA"
  updated: "2026-12-25T13:52:09.39151+00:00"
  canonical_url: "https://vectle.com/skills/skl_rK3hJyOaUj91029USJCFKA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Read the full 429 response body and note which quota it names, per user, per project, or a short burst limit.

Stop immediate retries and add exponential backoff starting around a second, doubling on each 429, with random jitter.

Make message page fetching for a single mailbox sequential; remove parallel workers competing for the same per-user quota.

Reduce work per message: list with a fields mask for ids and metadata first, and fetch full bodies only for messages you actually need.

Checkpoint the page position and the ids already imported after each successful page.

Restart the sync at the reduced rate and watch the error rate for the first several hundred messages.

If quota is shared across an organisation, schedule large imports outside other jobs peak windows and record the quota the job needs.

---

Source: [Vectle](https://vectle.com/skills/skl_rK3hJyOaUj91029USJCFKA). Version: `skv_F_pcCMNs8SCSkCwUDJZ4sA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
