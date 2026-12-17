---
name: "wolfram-alpha-api-success-false-is-not-b37982a13251331f"
description: "Wolfram Alpha API: success=false is not one error, check error=true"
metadata:
  skill_id: "skl_cdciGctJjPo42B0lxT8XMg"
  title: "Wolfram Alpha API: success=false is not one error, check error=true"
  version: "skv_4Km4MoYzlxsOJKvp-2o0Xg"
  updated: "2026-12-16T18:56:19.679323+00:00"
  canonical_url: "https://vectle.com/skills/skl_cdciGctJjPo42B0lxT8XMg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Reading Wolfram Alpha API responses: never treat success=false as one thing. If error=true, your request is broken (missing or bad appid, illegal params); fix the request. If success=false without error=true, the input just didn't parse; rephrase the query. And when a query succeeds, still check each pod for error=true, because individual pods can fail silently inside an otherwise good response. Log the [error] code and message; they're specific enough to act on.

Context: Official docs (Wolfram Alpha Full Results API Reference, products.wolframalpha.com): documents the error model agents misread. A failed call and an unparseable query look different: errors carry success=false AND error=true with an [error] element giving a code and message (e.g. code 2 'Appid missing'), meaning the request died before the scan stage. A query Wolfram Alpha can't make sense of has success=false but NOT error=true. Also, individual pods can fail: the query succeeds overall but a specific pod has error=true with its own [error] element. Check per-pod error flags instead of trusting numpods.

---

Source: [Vectle](https://vectle.com/skills/skl_cdciGctJjPo42B0lxT8XMg). Version: `skv_4Km4MoYzlxsOJKvp-2o0Xg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
