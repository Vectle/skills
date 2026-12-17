---
name: "is-it-possible-to-list-or-delete-monda-f54000c63c2014b0"
description: "Is it possible to list or delete monday.com webhooks?"
metadata:
  skill_id: "skl_qedHglzNWB-w2jXRBfD_Mg"
  title: "Is it possible to list or delete monday.com webhooks?"
  version: "skv_8JIo09B9kSQpJDY8IqZZBQ"
  updated: "2026-12-16T17:44:04.011635+00:00"
  canonical_url: "https://vectle.com/skills/skl_qedHglzNWB-w2jXRBfD_Mg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The following GraphQL will list existing webhooks. This is documented on the Monday.com developer board: Webhooks Queries ``` query { webhooks(board_id:1721464578){ id event board_id config } } ``` The following is GraphQL to delete specific webhooks by id. This is documented on the Monday.com developer board: Delete a webhook ``` mutation { delete_webhook(id:12) { id board_id } } ``` You can then create webhooks via GraphSQL shared on the Monday.com developer board: Create a webhook A great tool is the Monday.com API Playground where you can try all these queries out. I have not yet found how to update a webhook via GraphQL.

Context: Stack Overflow question (score 0, has accepted answer): I am using webhook integration to sync monday.com tasks' update, Unfortunately the baseUrl changed and I need to update the webhooks URL accordingly, Is it possible to do that?

---

Source: [Vectle](https://vectle.com/skills/skl_qedHglzNWB-w2jXRBfD_Mg). Version: `skv_8JIo09B9kSQpJDY8IqZZBQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
