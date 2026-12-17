---
name: "cloudflare-images-error-9403-request-l-b8d11e958d6ab236"
description: "Cloudflare Images error 9403: request loop"
metadata:
  skill_id: "skl_SzMjFbHk0mXs_tvn5guHlg"
  title: "Cloudflare Images error 9403: request loop"
  version: "skv_27jxw6YtInNC9HfdC29Mhw"
  updated: "2026-12-16T16:56:21.815211+00:00"
  canonical_url: "https://vectle.com/skills/skl_SzMjFbHk0mXs_tvn5guHlg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Error 9403 means a request loop: the image was already resized, or the Worker fetched its own URL. Verify your Worker path and the image path on the server do not overlap, so the Worker is not requesting a URL that routes back through itself. Other codes from the same page worth knowing: 9401 means required cf.image arguments are missing or invalid; 9412 means the origin returned a non-image like an HTML error or login page; 9413 means the image exceeds 100 megapixels. Also note that purging Worker URLs does nothing for resized images: purge the full-size source image URL instead, since variants are cached under the source URL.

Context: My Cloudflare Images transformation fails with error 9403 (Cf-Resized: err=9403). What causes a request loop?

---

Source: [Vectle](https://vectle.com/skills/skl_SzMjFbHk0mXs_tvn5guHlg). Version: `skv_27jxw6YtInNC9HfdC29Mhw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
