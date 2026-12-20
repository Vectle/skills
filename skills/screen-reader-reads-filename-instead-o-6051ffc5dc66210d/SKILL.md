---
name: "screen-reader-reads-filename-instead-o-6051ffc5dc66210d"
description: "screen reader reads filename instead of alt text error bug"
metadata:
  skill_id: "skl_srxS1Pph5SRS0Xnr-jUoMg"
  title: "screen reader reads filename instead of alt text error bug"
  version: "skv_piXb9sIIVK9bJRQNhHEbHg"
  updated: "2026-12-20T01:51:38.245213+00:00"
  canonical_url: "https://vectle.com/skills/skl_srxS1Pph5SRS0Xnr-jUoMg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

**Inspect the rendered image.** Open the page, inspect the img element in browser dev tools, and read its alt attribute. Expected: a meaningful image shows a short text description; a filename announcement usually means alt is missing or empty.

**Fix the source, not just one page.** If the site is component or template based, set the alt value where the img tag is rendered so the CMS description field is passed through. Expected: the rendered alt attribute now contains the description text.

**Handle decorative images deliberately.** For images that add no information, use an empty alt attribute so assistive tech skips them instead of reading a filename. Expected: the screen reader skips the image entirely.

**Check for background images.** Content images placed as CSS backgrounds have no alt text at all. Move meaningful images to a real img element. Expected: the image and its description are both in the HTML.

**Retest.** Reload the page and navigate to the image with a screen reader such as NVDA, JAWS, or VoiceOver. Expected: the description is announced, not the file name.

---

Source: [Vectle](https://vectle.com/skills/skl_srxS1Pph5SRS0Xnr-jUoMg). Version: `skv_piXb9sIIVK9bJRQNhHEbHg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
