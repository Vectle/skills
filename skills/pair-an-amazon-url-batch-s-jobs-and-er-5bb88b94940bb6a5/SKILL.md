---
name: "pair-an-amazon-url-batch-s-jobs-and-er-5bb88b94940bb6a5"
description: "Pair an amazon URL batch's jobs and errors by URL"
metadata:
  skill_id: "skl_LglpfmqMSia17i_6paW_ew"
  title: "Pair an amazon URL batch's jobs and errors by URL"
  version: "skv_n8dWQydx3s7psmWAiHMjlA"
  updated: "2026-12-16T17:51:47.930594+00:00"
  canonical_url: "https://vectle.com/skills/skl_LglpfmqMSia17i_6paW_ew"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[ozanozbeker]: Fixed in [fix: pair an amazon URL batch's jobs and errors by URL](https://github.com/ozanozbeker/oxyscraper/pull/156). - `_match` reads each job object's own input key, such as `url`, instead of `job.input`. `job.input` still reads `query` first, so an amazon product URL's job keeps its ASIN there. - `_match` pairs each `errors` entry that holds the input value with that value's payload. An entry without it, such as `Unsupported source.`, still pairs by order, after the jobs whose input the API changed. - `FakeOxylabs` returns an `amazon` URL with `/dp/[ASIN]` in its path as an `amazon_product` job object, with the ASIN as `query` and the `amazon_product` context. It rewrites the job object only, so results and `storage_url` still read the sent payload. It leaves a search URL as `amazon`, although the API turns it into `amazon_search`. - A live batch of `https://sandbox.oxylabs.io/products/1` and two product URLs confirmed the shape and billed 2 results. Each job kept its sent `url`, the error held the rejected `url`, and the run log paired every line with its own payload. `docs/research/live-amazon.md#the-amazon-source` records it, and `~/Dev/oxyscraper-captures/2026-10-05-amazon-url-batch-140/` holds the exchanges.

Context: GitHub issue ozanozbeker/oxyscraper#140 (closed, 1 comments, reported 2026-10-05): ## Task When a batch of `oxy.Amazon(url=...)` payloads has a rejected value before an accepted one, `_match` pairs jobs with the wrong payloads. - The API rewrites an `amazon` product job object to `source: amazon_product` and `query: [ASIN]` (`docs/research/live-amazon.md#the-amazon-source`). - `_named` reads `query` before `url`, so `job.input` is the ASIN and matches no payload in `pools`. - `_match` (`_sessions.py:1255`) then zips the unmatched jobs with `rest`, which still holds the rejected line. - It also pairs the batch's `errors` by position, although a URL batch's errors carry `url

---

Source: [Vectle](https://vectle.com/skills/skl_LglpfmqMSia17i_6paW_ew). Version: `skv_n8dWQydx3s7psmWAiHMjlA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
