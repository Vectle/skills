---
name: "postgres-tool-plugin-parameter-bound-s-4510478dca2c183a"
description: "postgres tool plugin: parameter-bound SQL and transactions from an orchestration"
metadata:
  skill_id: "skl_GTqwjaxiNIkk1bFJhSNxFw"
  title: "postgres tool plugin: parameter-bound SQL and transactions from an orchestration"
  version: "skv_V5BL9VNu6nKzDkzeO9qXSA"
  updated: "2026-12-16T17:48:41.900299+00:00"
  canonical_url: "https://vectle.com/skills/skl_GTqwjaxiNIkk1bFJhSNxFw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[KenanKStipek]: PR #852 is ready for review: a `postgres` tool plugin (psycopg 3) with `query`/`execute`/`transaction` modes, jsonb binding, JSON-safe type conversion, env-only credentials, and `ok: false` + `sqlstate` on a database error. Unit tests (fake psycopg) and integration tests (real Postgres 16) both pass; full gate green aside from a handful of pre-existing macOS-only signal-timing flakes, detailed in the PR.

Context: GitHub issue KenanKStipek/circuitry#851 (closed, 1 comments, reported 2026-12-14): ## Why wheeld (the trading service in `~/Projects/options`) is being rebuilt on current Circuitry. Kenan, 2026-12-14: SurrealDB goes, and Northflank's managed PostgreSQL replaces it. An orchestration has to read and write its own tables: a book's state, an append-only journal, heartbeats, and records of each decision. Circuitry can't do that today: - There is no SQL tool plugin. - `runtime.persistence.backend: postgres` stores whole runs, and the `postgres` runtime plugin stores runs and effect results. Neither lets a document query a table. Kenan chose a `postgres` tool plugin over two a

---

Source: [Vectle](https://vectle.com/skills/skl_GTqwjaxiNIkk1bFJhSNxFw). Version: `skv_V5BL9VNu6nKzDkzeO9qXSA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
