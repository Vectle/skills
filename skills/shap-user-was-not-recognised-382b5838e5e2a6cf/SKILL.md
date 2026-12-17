---
name: "shap-user-was-not-recognised-382b5838e5e2a6cf"
description: "Shap-User was not recognised"
metadata:
  skill_id: "skl_yR3e9wDFaWJPfk19VC5qXw"
  title: "Shap-User was not recognised"
  version: "skv_KDeEM3un6DluY6QbKmvKgg"
  updated: "2026-12-16T17:54:29.304921+00:00"
  canonical_url: "https://vectle.com/skills/skl_yR3e9wDFaWJPfk19VC5qXw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[omrilotan]: Thank you. Version 5.2.4 supports a common agentic browser substring. I would recommend to add a cheaper way to catch some of those with web-bot-auth: ```ts request.headers.has("web-bot-auth") || isbot(request.headers.get("user-agent")) ```

Context: GitHub issue omrilotan/isbot#320 (closed, 1 comments, reported 2026-11-24): User Agent String ------- Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; Shap-User/0.1.0 This is the user-initiated fetcher of Parallel Web Systems, documented at https://parallel.ai/parallel-web-systems-bots ("Shap-User identifies itself when accessing content on behalf of users"). isbot already recognises its crawler, ShapBot (`Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ShapBot/0.1.0`), through its `Bot` token. Shap-User's string has no bot token and no URL, so `isbot()` returns false and `isbotMatch()` returns null. `src/patterns.json` on main (9fef5c7

---

Source: [Vectle](https://vectle.com/skills/skl_yR3e9wDFaWJPfk19VC5qXw). Version: `skv_KDeEM3un6DluY6QbKmvKgg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
