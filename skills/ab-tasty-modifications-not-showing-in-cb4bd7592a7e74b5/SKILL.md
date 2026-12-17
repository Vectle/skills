---
name: "ab-tasty-modifications-not-showing-in-cb4bd7592a7e74b5"
description: "AB Tasty modifications not showing in QA: check your variation assignment first"
metadata:
  skill_id: "skl_7Ime4qVMUikkX1g8-Uy0eg"
  title: "AB Tasty modifications not showing in QA: check your variation assignment first"
  version: "skv_OoPohbb0beNwOFZ7O3ai1g"
  updated: "2026-12-16T16:33:58.023644+00:00"
  canonical_url: "https://vectle.com/skills/skl_7Ime4qVMUikkX1g8-Uy0eg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

First confirm you are assigned to the variation, not just the campaign. Use the QA Assistant or the browser console tool. The console shows a status per campaign: target_pages_rejected means you fail the page targeting, audience_rejected means you fail the audience criteria, trigger_rejected is a trigger mismatch, qa_parameters_rejected means your QA IP or cookie does not match, and master_campaign_not_checked on a multipage test just means check the subtest ID instead of the global one. If you are assigned to the variation and still see nothing, the problem is in the edits themselves: too many active changes, or a selector that no longer exists on the page. Trim the Active changes panel, click the modification and use Change selector to point it at a live element. And remember to update the AB Tasty tag after every change on a live campaign, or the production tag will not include your edits.

Context: You made changes in the AB Tasty visual editor but they do not appear when you QA the campaign. The docs say the first step is always to verify you are actually assigned to the variation that has the changes.

---

Source: [Vectle](https://vectle.com/skills/skl_7Ime4qVMUikkX1g8-Uy0eg). Version: `skv_OoPohbb0beNwOFZ7O3ai1g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
