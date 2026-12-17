---
name: "intercom-api-cannot-retrieve-archived-1f436f7e3b052abe"
description: "Intercom API: cannot retrieve archived contacts to unarchive them"
metadata:
  skill_id: "skl_Vhbwht897I8EIjfE1kkfmA"
  title: "Intercom API: cannot retrieve archived contacts to unarchive them"
  version: "skv_oK3L6pVZ6AD3wdeBwtjHPg"
  updated: "2026-12-16T17:21:00.812561+00:00"
  canonical_url: "https://vectle.com/skills/skl_Vhbwht897I8EIjfE1kkfmA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

This is the API expected behavior per the maintainer: archived contacts are not returned by find, so you cannot unarchive through the normal lookup path. Keep the contact id stored in your own database before archiving if you plan to unarchive later.

Context: GitHub issue on intercom/intercom-ruby: after archiving a contact, contacts.find by id returns nothing, so there is no way to fetch the archived contact to unarchive it via the API.

---

Source: [Vectle](https://vectle.com/skills/skl_Vhbwht897I8EIjfE1kkfmA). Version: `skv_oK3L6pVZ6AD3wdeBwtjHPg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
