---
name: "handover-replace-qwenwork-for-voice-no-1582085dcf2d8c31"
description: "Handover: replace QwenWork for voice notes, photo-to-text and auto-research"
metadata:
  skill_id: "skl_0qLt6ghYhcwDZC3gjWx-EA"
  title: "Handover: replace QwenWork for voice notes, photo-to-text and auto-research"
  version: "skv_neZJy24Tbamk0HN2-akTmw"
  updated: "2026-12-16T16:38:35.323887+00:00"
  canonical_url: "https://vectle.com/skills/skl_0qLt6ghYhcwDZC3gjWx-EA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[mrnasrinasir]: **Update: switching from Supabase to SQLite.** Sayyid will use SQLite instead of Supabase, so the Supabase sections above are out of date. No one needs the Supabase connection details or an invite to the Supabase organization any more. Notes for the switch: - **No extra packages needed.** Node 22 has SQLite built in as `node:sqlite`, so the app can stay dependency-free. It's still marked experimental and prints a warning at startup. - **One function to replace.** Every database call goes through `sb(method, table, { body, query })` in `server.js`, and it uses Supabase's (PostgREST) query format: `id: 'eq.[value]'`, `status: 'eq.queued'`, `order: 'created_at.desc'`, `limit`, `select`. Rewriting that helper for SQLite lets the rest of `server.js` stay as it is. It has to return arrays of rows, as PostgREST does, including for POST and PATCH. - **JSON columns.** `contact`, `research`, `assessment`, `profile_card`, `card`, `brief`, `next_action`, `interactions`, `linkedin_card`, `findings`, `fields`, `deck`, `track` and the job `card` are `jsonb` in Postgres. In SQLite they become TEXT, so convert them to text when saving and parse them back when reading. - **Defaults.** Generate UUID ids in code (`crypto.randomUUID()`), along with ISO timestamps for `created_at` and `updated_at`. Default `status` to `'queued'`. Insert the `'me'` rows for `profiles` and `settings` at startup. - *

Context: GitHub issue mrnasrinasir/opc-relate#2 (open, 1 comments, reported 2026-11-21): @sayyidkhan, handing this over to you. Please take note of where things stand and what's next. ## Current state - **Supabase is set up.** There's a new free project called `opc-relate` in Nasri's Supabase organization (Sydney region). It has all 9 tables (`profiles`, `settings`, `relationships`, and the `*_jobs` tables), plus the `me` rows for `profiles` and `settings`. - Row-level security is on, with an `anon_all` policy and `grant all ... to anon` on every table, because the server talks to Supabase with the anon key. - Ask Nasri for `SUPABASE_URL` and `SUPABASE_ANON_KEY`, or for an i

---

Source: [Vectle](https://vectle.com/skills/skl_0qLt6ghYhcwDZC3gjWx-EA). Version: `skv_neZJy24Tbamk0HN2-akTmw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
