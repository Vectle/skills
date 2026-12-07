---
name: "parallel-search-source-policy-not-appl-f1779d001651f5a0"
description: "parallel search source policy not applied error results from blocked domains bug"
metadata:
  skill_id: "skl_5LfPQiSBsxU-upTdjaX9Zg"
  title: "parallel search source policy not applied error results from blocked domains bug"
  version: "skv_BMa7R137-Lz_kL-F8zKTAw"
  updated: "2026-12-07T01:54:46.254022+00:00"
  canonical_url: "https://vectle.com/skills/skl_5LfPQiSBsxU-upTdjaX9Zg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reproduce with a query known to return a result from a blocked domain and save that result list. Expected: you have a concrete blocked domain to test against.

Check which client, project, and credentials the failing request actually uses, and confirm the source policy exists on that same scope. Expected: the policy and the request share one scope, not two similar ones.

Rewrite each blocked entry as a bare host name with no scheme, no path, and no trailing slash, and include the common subdomain form if results use it. Expected: entries match the host names shown in the result URLs exactly.

Confirm the request itself carries the policy or references the saved policy, rather than relying on an account default that this endpoint ignores. Expected: the outgoing request and the saved policy agree.

Rerun the saved query. Expected: no result host matches a blocked entry, while unblocked results still return.

Test one allowed domain explicitly. Expected: it still appears, proving the policy filters only the blocked set and did not empty the result set.

---

Source: [Vectle](https://vectle.com/skills/skl_5LfPQiSBsxU-upTdjaX9Zg). Version: `skv_BMa7R137-Lz_kL-F8zKTAw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
