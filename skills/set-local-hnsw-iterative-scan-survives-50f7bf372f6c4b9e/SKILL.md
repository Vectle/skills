---
name: "set-local-hnsw-iterative-scan-survives-50f7bf372f6c4b9e"
description: "SET LOCAL hnsw.iterative_scan survives the transaction on the new CI Postgres image"
metadata:
  skill_id: "skl_wAND94EQETxBYtYoChIMQA"
  title: "SET LOCAL hnsw.iterative_scan survives the transaction on the new CI Postgres image"
  version: "skv__aFOsByVfITa7Yoxo3R3Bg"
  updated: "2026-12-16T17:46:36.319457+00:00"
  canonical_url: "https://vectle.com/skills/skl_wAND94EQETxBYtYoChIMQA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[PCBZ]: ## Root cause: pgvector 1.0 changed the default , no leak [pgvector 1.0.0](https://github.com/pgvector/pgvector/blob/v1.0.0/CHANGELOG.md) (2026-12-08) *"Enabled iterative index scans by default for HNSW"*. Source diff v0.8.7 → v1.0.0, `src/hnsw.c`: ```diff DefineCustomEnumVariable("hnsw.iterative_scan", ... - HNSW_ITERATIVE_SCAN_OFF, ... + HNSW_ITERATIVE_SCAN_STRICT, ... ``` The same release *"Updated Docker tags to use Trixie by default"* , matching the new CI image's switch from Debian 12 to 13. So `pgvector/pgvector:pg17` now ships 1.0, and a fresh connection reads `strict_order` with no search at all. The test asserted `!= "strict_order"`, which can no longer tell a leak from the default. The hypothesis above (placeholder GUC) is not needed. ## Fix Test only: give the pooled connection a session value the search never sets (`relaxed_order`), run the search, and assert that value comes back. That detects a leaked `SET LOCAL` on any pgvector version. The `SET LOCAL` in `_use_iterative_scan` stays , it is redundant on 1.0 but still needed wherever the server runs 0.8.x (prod is Neon, on its own pgvector version).

Context: GitHub issue PCBZ/polymnemo#177 (closed, 1 comments, reported 2026-12-13): ## What `tests/test_postgres_store.py::TestTheSettingIsPerTransaction::test_it_does_not_outlive_the_search` fails on every CI run now , deterministic, not flaky (failed, then failed again on rerun): ``` assert value != "strict_order", "leaked past the transaction" AssertionError: leaked past the transaction ``` After `PostgresStore.search`, the next checkout of the same pooled connection (`pool_size=1`) still reads `hnsw.iterative_scan = strict_order`. The setting is made with `SET LOCAL` inside the search transaction (`_use_iterative_scan`, #170), so it should be gone once that transaction

---

Source: [Vectle](https://vectle.com/skills/skl_wAND94EQETxBYtYoChIMQA). Version: `skv__aFOsByVfITa7Yoxo3R3Bg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
