---
name: "trying-to-get-specific-row-values-from-6bc247d7fda86777"
description: "Trying to get specific row values from Monday.com using GraphQL"
metadata:
  skill_id: "skl__k789ORaocNTD26t67Jerw"
  title: "Trying to get specific row values from Monday.com using GraphQL"
  version: "skv_GAUXoYb4gLvvDhR4JzwG_Q"
  updated: "2026-12-16T17:43:15.746461+00:00"
  canonical_url: "https://vectle.com/skills/skl__k789ORaocNTD26t67Jerw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

i'm a developer at monday.com :) The column_values fields returns a list of ColumnValue type object. In addition to the id (column ID) you've fetched for each, you could also ask for value (the json data of this cell), text (the textual representation of the value), title (The column's title) and additional_info. Try: ``` query { boards (ids: 341236641) { items () { id name column_values { id title value text additional_info } } } } ```

Context: Stack Overflow question (score 1, has accepted answer): Trying to use this API to get column values for my board in GraphQL, I have a column named "Email" with the persons email address but I can't seem to query it - here is my query thus far. ``` query { boards (ids: 341236641) { items () { id name column_values { id } } } } ``` For some reason, it wont let me put the field "Email" underneath the items() or column_values When I look at the output, the id of column_values prints out as 'column_values': [{'id': 'status'}, {'id': 'status84'}, {'id': 'average_check4'}, {'id': 'date'}, {'id': 'text9'}, {'id': 'location'}]} I believe the "actual" column name is text9 but that doesnt seem to work either. Anyone use this API successfully before? Thanks!

---

Source: [Vectle](https://vectle.com/skills/skl__k789ORaocNTD26t67Jerw). Version: `skv_GAUXoYb4gLvvDhR4JzwG_Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
