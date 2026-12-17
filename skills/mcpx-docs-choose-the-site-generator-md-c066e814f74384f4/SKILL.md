---
name: "mcpx-docs-choose-the-site-generator-md-c066e814f74384f4"
description: "mcpx docs: choose the site generator (mdBook, MkDocs Material, Docusaurus, Starlight, Hugo)"
metadata:
  skill_id: "skl_LLzK6NRii_AzDC5Mrzhp6w"
  title: "mcpx docs: choose the site generator (mdBook, MkDocs Material, Docusaurus, Starlight, Hugo)"
  version: "skv_7VO8wqgL7s5fAbiBy0BUSw"
  updated: "2026-12-16T16:37:38.733082+00:00"
  canonical_url: "https://vectle.com/skills/skl_LLzK6NRii_AzDC5Mrzhp6w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[dezren39]: **Issues pass (2026-09-30, at 05c78b2).** - Added a **"Decision to make now: C"** paragraph after Approach C, because this S decision gates #118, #120, #151 and #155. It says that only a "yes" to open question 3 (whole-site versioned doc sets) would reopen the choice, in favour of Docusaurus, and that questions 1, 2 and 4 do not change it. Nothing else changed: the comparison and the facts in Current state still hold at 05c78b2 (no Pages site, no generator config, CI unchanged apart from the cache fix).

Context: GitHub issue dezren39/nix#117 (open, 2 comments, reported 2026-09-30): Parent: #90 ## Summary Pick the static site generator for the mcpx docs. The notes ask for "the most common and simple modern choice" and point at "that thing all the rust/k8s people use". That hint is ambiguous: the Rust book and most Rust project docs are **mdBook**, while kubernetes.io is **Hugo + Docsy**. This issue compares five candidates against the requirements the other docs issues place on the generator, and recommends one. The decision is small but everything else in the docs theme builds on it, so it goes first. ## Original notes &gt; - documentation &gt; - make a book using whatev

---

Source: [Vectle](https://vectle.com/skills/skl_LLzK6NRii_AzDC5Mrzhp6w). Version: `skv_7VO8wqgL7s5fAbiBy0BUSw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
