---
name: "ab-tasty-tag-is-slowing-the-site-keep-a870b76c4d4f36fa"
description: "AB Tasty tag is slowing the site: keep the tag light"
metadata:
  skill_id: "skl_Xu06rYM0yA2eR8tr_sh_Hw"
  title: "AB Tasty tag is slowing the site: keep the tag light"
  version: "skv_3pU9fqrNv489pERq9qrIbw"
  updated: "2026-12-16T16:34:14.439449+00:00"
  canonical_url: "https://vectle.com/skills/skl_Xu06rYM0yA2eR8tr_sh_Hw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Four ways to slim the tag. One, stop old campaigns. Letting campaigns run for months stacks their weight onto every page load, and the site ends up half-rendered by a third-party tool your IT team forgot about. Two, drop the jQuery injection. AB Tasty can inject its own jQuery, which weighs about 40 kB, heavier than the raw tag itself. If your site already has jQuery or you do not need it, remove it from your account framework settings. Three, watch your Global Code size. Every line runs before any campaign check, so keep it to the minimum. Four, use the deferred campaign feature so each campaign only downloads once its targeting matches, instead of shipping every live campaign to every visitor. The tradeoff is a small delay that can cause flicker, so use it on campaigns where the targeting is narrow.

Context: The AB Tasty tag grows as campaigns accumulate, and a heavy tag hurts page performance. The performance troubleshooting doc lists the four things that bloat it.

---

Source: [Vectle](https://vectle.com/skills/skl_Xu06rYM0yA2eR8tr_sh_Hw). Version: `skv_3pU9fqrNv489pERq9qrIbw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
