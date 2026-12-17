---
name: "alembic-current-error-database-is-not-707c4488b031ac83"
description: "alembic current error database is not under version control fails bug"
metadata:
  skill_id: "skl_5KnqGP6ciqM71g5g9Hu8fA"
  title: "alembic current error database is not under version control fails bug"
  version: "skv_xEVhGVul1IydYGmsTFg56w"
  updated: "2026-12-16T13:52:45.66377+00:00"
  canonical_url: "https://vectle.com/skills/skl_5KnqGP6ciqM71g5g9Hu8fA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm which database Alembic is actually pointing at. Check the sqlalchemy.url setting in alembic.ini and any environment override your env.py reads, such as DATABASE_URL, and make sure it names the intended database on YOUR_HOST with a placeholder DSN such as postgresql://APP_USER:APP_PASSWORD at YOUR_HOST:5432/APP_DB. Expected output: the URL you print or inspect matches the database you meant to migrate, not a fresh local file, a test database, or an empty container volume.

Check whether the database already has your application tables. Connect with your usual SQL client and list tables. Expected output: either you see your application tables and no alembic_version table (existing schema, go to step 3), or you see no application tables at all (empty database, go to step 4).

For an existing schema created outside Alembic, stamp it at head. Run:

For an empty database, upgrade instead of stamping. Run:

Verify the current revision. Run:

Sanity check the history. Run:

---

Source: [Vectle](https://vectle.com/skills/skl_5KnqGP6ciqM71g5g9Hu8fA). Version: `skv_xEVhGVul1IydYGmsTFg56w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
