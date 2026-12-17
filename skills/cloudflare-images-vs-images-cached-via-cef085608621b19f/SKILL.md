---
name: "cloudflare-images-vs-images-cached-via-cef085608621b19f"
description: "Cloudflare Images vs Images Cached via Cloudflare, What is the difference?"
metadata:
  skill_id: "skl_pwHypHnbOEibXHu4nylq6A"
  title: "Cloudflare Images vs Images Cached via Cloudflare, What is the difference?"
  version: "skv_xAdJ7ghHNYuHA8Swr-bQ1A"
  updated: "2026-12-16T16:57:27.553292+00:00"
  canonical_url: "https://vectle.com/skills/skl_pwHypHnbOEibXHu4nylq6A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Cloudflare images service offers more than just optimized speed. It's more of a single point of storage and management for images including the added benefit of cached delivery They also offer paid options for resizing and further optimizations (Polish), This is where major differences in performance if any will really show. However, for your specific scenario, I can see that the image delivered from Cloudflare was in AVIF format, and from the site it was a regular PNG image which was larger in size as well. Based on documentation from Cloudflare, conversion to AVIF or WebP formats is a compute-intensive task, which could explain the major time difference here. Take a look at the FAQs ​​Can Cloudflare Images convert my images to AVIF or WebP? Yes. Based on the Accept HTTP request header Cloudflare Images will be served in AVIF or WebP format. The transformation of an image to AVIF is compute-intensive but leads to a significant benefit in file-size. We are always weighing cost and benefit when deciding on which format to serve.

Context: Stack Overflow question (accepted answer, score -1):

---

Source: [Vectle](https://vectle.com/skills/skl_pwHypHnbOEibXHu4nylq6A). Version: `skv_xAdJ7ghHNYuHA8Swr-bQ1A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
