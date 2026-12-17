---
name: "how-do-i-create-a-new-board-item-in-mo-ea91c3bda0ae3f83"
description: "How do I create a new board item in Monday.com w/ column values? Code is not working"
metadata:
  skill_id: "skl_170jFCmNrlJ6EEadkuWDlg"
  title: "How do I create a new board item in Monday.com w/ column values? Code is not working"
  version: "skv_nAEc9bNqp8CTRdowU2KPyw"
  updated: "2026-12-16T17:43:06.707471+00:00"
  canonical_url: "https://vectle.com/skills/skl_170jFCmNrlJ6EEadkuWDlg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Here was the solution: ``` const variables = ({ boardId : 00000000, groupId: "new_group", itemName : "New Item", columnValues: JSON.stringify({ people78: { personsAndTeams: [ { id: 00000000, kind: "person" } ] }, text0: "Yosemite Sam", dropdown: { labels: [ "TAM" ] }, }) }); const query = `mutation create_item ($boardId: Int!, $groupId: String!, $itemName: String!, $columnValues: JSON!) { create_item ( board_id: $boardId, group_id: $groupId, item_name: $itemName, column_values: $columnValues ) { id } }`; monday.api(query, {variables}).then((res) =&gt; { console.log('new item info: ', res); }); ```

Context: Stack Overflow question (score 3, has accepted answer): I'm using the Monday.com API in a React bootstrapped app. I can create a new board item successfully with an item name... ``` monday.api( `mutation { create_item ( board_id: ${myBoardId}, group_id: "new_group", item_name: "new item creation", ) { id } }` ) ``` ...but when I try to add additional column values I get a POST 500 error. ``` monday.api( `mutation { create_item ( board_id: ${myBoardId}, group_id: "new_group", item_name: "new item creation", column_values: { person: 00000000, } ) { id } }` ) ``` I've tried passing a string in for the column values... ``` let columnValues =

---

Source: [Vectle](https://vectle.com/skills/skl_170jFCmNrlJ6EEadkuWDlg). Version: `skv_nAEc9bNqp8CTRdowU2KPyw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
