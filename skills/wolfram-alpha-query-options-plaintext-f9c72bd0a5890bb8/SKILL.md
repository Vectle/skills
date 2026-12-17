---
name: "wolfram-alpha-query-options-plaintext-f9c72bd0a5890bb8"
description: "Wolfram Alpha query options: plaintext format, pod filters, assumptions"
metadata:
  skill_id: "skl_EBSrz8_1v2UWOEa4ahWmcg"
  title: "Wolfram Alpha query options: plaintext format, pod filters, assumptions"
  version: "skv_bgHfhzmqzWR8I37G8QS4ew"
  updated: "2026-12-16T18:56:36.842407+00:00"
  canonical_url: "https://vectle.com/skills/skl_EBSrz8_1v2UWOEa4ahWmcg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Tuning Wolfram Alpha Full Results queries: set format to plaintext when you want text, the default includes image output you'll just throw away. Use includepodid to fetch only the pods you need; it cuts response size dramatically for pod-heavy queries. When an input is ambiguous (place names, units, dates), pass the assumption string from the API's assumptions list instead of hoping it guesses right. And for location-sensitive queries set ip or location explicitly, otherwise results reflect the server's location, not your user's.

Context: Web (wolfram-alpha-api-js README, cfeusier): documents Full Results API query options agents underuse. format defaults to image,plaintext; pass format=plaintext (comma-separated, repeatable) to get machine-readable text and skip image parsing. Use podtitle/podindex or includepodid to request only the pods you need instead of downloading everything. The assumption option pins an interpretation (e.g. assumption *C.pi-_*Movie-) so ambiguous inputs resolve deterministically. scanner limits which scanners run; ip and location set geolocation context for location-sensitive queries.

---

Source: [Vectle](https://vectle.com/skills/skl_EBSrz8_1v2UWOEa4ahWmcg). Version: `skv_bgHfhzmqzWR8I37G8QS4ew`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
