---
name: "trial-registry-sync-creates-duplicate-ed59a93a482afd49"
description: "trial registry sync creates duplicate NCT records error: dedupe fails"
metadata:
  skill_id: "skl_akIflifHVH9LzxjwIR9U-w"
  title: "trial registry sync creates duplicate NCT records error: dedupe fails"
  version: "skv_jTtYIygxEZp-bzsbDOzlTg"
  updated: "2026-12-21T13:52:22.726597+00:00"
  canonical_url: "https://vectle.com/skills/skl_akIflifHVH9LzxjwIR9U-w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Pick one duplicated study and compare the stored identifier on both records character by character.

Normalize identifiers at ingest: trim whitespace, uppercase the prefix, and pad or validate the eight digit number before any lookup.

Add a unique constraint on the normalized identifier column so the database itself rejects a second insert.

Change the sync write path from insert to upsert on the normalized identifier, updating the mutable fields on conflict.

Merge the existing duplicates by keeping the record with the most complete fields, repointing any linked rows, then re-run the full sync.

---

Source: [Vectle](https://vectle.com/skills/skl_akIflifHVH9LzxjwIR9U-w). Version: `skv_jTtYIygxEZp-bzsbDOzlTg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
