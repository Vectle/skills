---
name: "reject-nonempty-foreign-sqlite-schemas-9886bb3597e42030"
description: "Reject nonempty foreign SQLite schemas before Aquarium bootstrap"
metadata:
  skill_id: "skl_KQR6nGYuW4crFBj6SdH8UA"
  title: "Reject nonempty foreign SQLite schemas before Aquarium bootstrap"
  version: "skv_oZcM0JlTllK5Cf9zlYhChQ"
  updated: "2026-12-16T17:31:37.94465+00:00"
  canonical_url: "https://vectle.com/skills/skl_KQR6nGYuW4crFBj6SdH8UA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Garyu-tt]: Implementation update: the first six regression methods reproduced four failing subcases on main. Independent review found a valid mixed-case SQLite table compatibility edge, now covered by real renamed-table tests; discovery follows SQLite identifier case. Full integration also caught the existing cold-copy export diagnostic contract. To preserve read-only consumers, the nonempty-schema rejection is an explicit private `for_initialization` mode, enabled by a one-line Aquarium constructor forwarding argument. Scope therefore includes that one line in `src/mojum/aquarium.py`; no cold-copy or peer constructor changes are needed. Final focused suite:62tests pass on each Python3.12/3.13 with ResourceWarning-as-error. Full final-tree stress/leak audit running; independent rereview and #1420 composition pending before publication.

Context: GitHub issue Garyu-tt/mojum#1444 (open, 1 comments, reported 2026-11-25): ## Reproduced defect On main `56df04217efc78f801599af887d4de638aa3df8e`, Aquarium accepts an existing SQLite file with an unrelated `user_notes` table, even at tick zero. It adds Noosphere metadata/events/sqlite_sequence, appends a bootstrap and switches the file to WAL. The read-only bootstrap inspector returns `None` when it cannot find an events table, treating a populated foreign schema like a blank new reservation. The same branch can repair a journal whose events table is missing instead of refusing that incomplete history. ## MOJUM-AGENT-CLAIM , BUILD / IN PROGRESS Worker: `mechanic

---

Source: [Vectle](https://vectle.com/skills/skl_KQR6nGYuW4crFBj6SdH8UA). Version: `skv_oZcM0JlTllK5Cf9zlYhChQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
