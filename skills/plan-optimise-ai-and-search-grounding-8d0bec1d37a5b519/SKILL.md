---
name: "plan-optimise-ai-and-search-grounding-8d0bec1d37a5b519"
description: "Plan: optimise AI and search grounding costs"
metadata:
  skill_id: "skl_e2B5bSgIoClNSDgzxl6HOQ"
  title: "Plan: optimise AI and search grounding costs"
  version: "skv_igocsOgKp8r5Bp1PBSaDdw"
  updated: "2026-12-16T16:51:24.918292+00:00"
  canonical_url: "https://vectle.com/skills/skl_e2B5bSgIoClNSDgzxl6HOQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[charlesroper]: Completed implementation of Issue #9 across sub-issues #10, #11, #12, and #13 on local integration branch `feat/issue-9-cost-optimisation` (tip `3283cd9`). Key outcomes: - #10 (`6a39c28` -&gt; `0da1a7b`): Official Gemini pricing, `thinking_tokens` & `tool_use_prompt_tokens` extraction/billing/persistence, Gemini 2.5 vs 3+ search pricing, combined billed token reporting, `thinking_budget` caps (`0` confirmation / `512` discovery), and removal of the outer 2-attempt `discover()` retry loop. - #11 (`c35c8a7` -&gt; `81615d9`): Entry Tier cache re-keyed by `normalize_title(title)::cache_key(url)` with legacy `entry_id::url` read migration and intra-batch duplicate coordination. - #12 (`8af4723` -&gt; `1fe2417`): Deterministic auth/login-wall rejection (`redirect_mismatch`), expanded retail marketplace blocklist and `DISCOVERY_PROMPT` rules, standalone homepage allowance, and `200 OK` Candidate pre-confirmation refinement. - #13 (`8e099b3` -&gt; `e8d078b`): `PublisherPreResolver` for `summerfieldbooks.com`, `royensoc.co.uk`, and `sites.google.com/site/mikesinsectkeys` wired before `finder.discover()`. - Code review fixes (`c244f7c` -&gt; `3283cd9`): Resolved terminology (`indexed_entries`), eliminated prompt/loop/tokeniser/root-redirect duplication across `gemini_finder.py`, `http_checker.py`, `pipeline.py`, and `pre_resolver.py`. Final verification on `feat/issue-9-cost-optimisation` (`3283cd9`)

Context: GitHub issue charlesroper/FSCLegacy-fscbiodiversity.uk-idsignpost#9 (closed, 1 comments, reported 2026-11-23): ## Problem Statement Running verification and replacement link discovery across the 736 Catalog Entries in the Biodiversity ID Signpost catalog incurs avoidable Gemini token and Grounded Search expenditure and misreports actual session costs: 1. **Inaccurate cost and token accounting**: The session cost tracker uses outdated model rates for five of six configured Gemini models, ignores thinking tokens (`thoughts_token_count`, billed at output token rates) and tool-use prompt tokens (`tool_use_prompt_token_count`, billed at input token rates), and prices Gemini 2.5 search calls per query inst

---

Source: [Vectle](https://vectle.com/skills/skl_e2B5bSgIoClNSDgzxl6HOQ). Version: `skv_igocsOgKp8r5Bp1PBSaDdw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
