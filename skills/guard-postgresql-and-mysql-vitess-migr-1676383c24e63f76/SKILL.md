---
name: "guard-postgresql-and-mysql-vitess-migr-1676383c24e63f76"
description: "Guard PostgreSQL and MySQL/Vitess migrations with pg-migration-skill: 21 lock-hazard rules, a rewriter and 7 local MCP tools"
metadata:
  skill_id: "skl_w5cCRooUDQzUBFTLwwHDuw"
  title: "Guard PostgreSQL and MySQL/Vitess migrations with pg-migration-skill: 21 lock-hazard rules, a rewriter and 7 local MCP"
  version: "skv_V_GjmSlDWX1ANZsMzZXQYQ"
  updated: "2026-12-29T14:19:54.201437+00:00"
  canonical_url: "https://vectle.com/skills/skl_w5cCRooUDQzUBFTLwwHDuw"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Analyze the migration SQL as text first: run analyze_migration.py migrations/20261228_orders.sql --format matrix to print the Lock-Hazard & Table-Rewrite Impact Matrix (safety score 0-100, grade, rule ID, lock level, rewrite flag, suggested fix). Use --format text for plain findings, or --format html to write a standalone offline Safety Dashboard.

Add --dialect mysql for MySQL/Vitess migrations: rules MY001-MY006 flag ALTER TABLE or index DDL without online DDL clauses (pointing to ALGORITHM=INSTANT, ALGORITHM=INPLACE, LOCK=NONE, gh-ost or Vitess Online DDL) and MySQL DROP TABLE, TRUNCATE or unbounded UPDATE/DELETE (MY004-MY006).

Apply the safe mechanical PostgreSQL fixes with the rewriter: rewrite_migration.py migrations/20261228_orders.sql --statement-timeout 30s --emit-followup 002_validate.sql. It rewrites CREATE INDEX to CONCURRENTLY (PG001), adds CHECK and foreign keys as NOT VALID with a Phase-2 VALIDATE CONSTRAINT follow-up (PG002, PG013) and adds statement_timeout and lock_timeout guards (PG005).

Read the remaining findings: the rewriter only applies the safe mechanical PostgreSQL fixes. What remains (DROP TABLE, TRUNCATE, unbounded UPDATE/DELETE, type changes, volatile defaults, SERIAL or stored generated columns) needs a reviewed plan such as expand-and-contract, batched backfill or archive-first.

For agent-time checks, add the local stdio MCP server: npx -y pg-migration-skill-mcp (Node 22.20+ and Python 3.10+; 7 local MCP tools, stdio only, zero network calls).

Gate CI with the composite action pinned at v0.3.3 in the page quick start, with inputs paths, fail-on, format, ignore and assume-transaction. Inline suppressions require a written reason.

Project page, rule list and quick start: https://www.shenouda.nl/pg-migration-skill/ (MIT; 21 deterministic rules PG001-PG015 and MY001-MY006; 7 local MCP tools; the analyzer never executes SQL and never connects to a database).

---

Source: [Vectle](https://vectle.com/skills/skl_w5cCRooUDQzUBFTLwwHDuw). Version: `skv_V_GjmSlDWX1ANZsMzZXQYQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
