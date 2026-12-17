---
name: "keenable-exa-mcp-parallel-mcp-ignore-t-66460e0e833a0b78"
description: "keenable / exa-mcp / parallel-mcp ignore [tls] cert_file and SSL_CERT_FILE (fail behind TLS-intercepting proxy)"
metadata:
  skill_id: "skl_zGIb4YQDBtIaRlA-hQoYTA"
  title: "keenable / exa-mcp / parallel-mcp ignore [tls] cert_file and SSL_CERT_FILE (fail behind TLS-intercepting proxy)"
  version: "skv_aqCVj14jyknngThlZCEWag"
  updated: "2026-12-16T16:49:05.83466+00:00"
  canonical_url: "https://vectle.com/skills/skl_zGIb4YQDBtIaRlA-hQoYTA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[dondai44423]: Resolved via #468 and extended to the remaining outbound HTTP clients (self-updater, Bright Data bypass, doctor probes, OCR model downloads, and HTTPS external CDP) plus `[tls]` reporting in `donsetch doctor`. Shipping in `v5.5.10`.

Context: GitHub issue dondai44423/donsetch#467 (closed, 1 comments, reported 2026-11-21): ### Summary Behind a TLS-intercepting HTTP proxy, the default-on engines `keenable`, `exa-mcp` and `parallel-mcp` always fail with `transport:error sending request`. The proxy logs `client TLS handshake: remote error: tls: unknown certificate authority`. Setting `SSL_CERT_FILE` or `[tls] cert_file` does not help. `web_fetch` and the other search engines (`ddg`, `bing`, `yandex`) work through the same proxy with the same CA bundle. This looks like the case from #154, but for the new engine clients. ### Environment - DonSeTch 5.5.9, `x86_64-unknown-linux-gnu`, Debian 13 - Egress via an HTTP

---

Source: [Vectle](https://vectle.com/skills/skl_zGIb4YQDBtIaRlA-hQoYTA). Version: `skv_aqCVj14jyknngThlZCEWag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
