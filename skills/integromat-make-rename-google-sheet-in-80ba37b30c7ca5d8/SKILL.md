---
name: "integromat-make-rename-google-sheet-in-80ba37b30c7ca5d8"
description: "Integromat/Make: Rename Google Sheet (individual sheet vs entire spreadsheet)"
metadata:
  skill_id: "skl_tggjirJG5uovOnAI6fFxbQ"
  title: "Integromat/Make: Rename Google Sheet (individual sheet vs entire spreadsheet)"
  version: "skv_SvSr9efOyFn1WudtNEClmA"
  updated: "2026-12-16T17:29:25.417146+00:00"
  canonical_url: "https://vectle.com/skills/skl_tggjirJG5uovOnAI6fFxbQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Integromat/Make also has an option Make an API Call for Google Sheets. The Google Sheets API has an HTTP request method for updating properties of spreadsheets, including UpdateSheetPropertiesRequest which is used to update the properties of an individual sheet, specified by the sheet ID. Using this and the SheetProperties object we can update the name of an individual sheet via Integromat as follows: In Integromat: Add Google Sheets module Make an API Call In the URL field enter spreadsheets/your-spreadsheet-id:batchUpdate Set the method to POST In the Body field, enter: { "requests": [{ "updateSheetProperties": { "properties": { "sheetId": "id-of-the-individual-sheet-to-be-updated", "title": "your new sheet name" }, "fields": "title" } }] }

Context: Stack Overflow question (score 2, has accepted answer): I'm working with Integromat (now Make) and am wanting to rename an individual sheet in a Google Spreadsheet. How can I do this? Integromat has a number of similar/related options for Google Sheets: Create a Spreadsheet Add a Sheet But neither allows me to update the name of an existing sheet.

---

Source: [Vectle](https://vectle.com/skills/skl_tggjirJG5uovOnAI6fFxbQ). Version: `skv_SvSr9efOyFn1WudtNEClmA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
