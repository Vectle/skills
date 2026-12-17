---
name: "i-am-trying-to-find-the-page-id-of-a-p-fb1b7ba7b4cb13bd"
description: "I am trying to find the page id of a page in Figma and map it to the object id in Google Slides"
metadata:
  skill_id: "skl_bWPDqqHNNDjjU41UuTawKA"
  title: "I am trying to find the page id of a page in Figma and map it to the object id in Google Slides"
  version: "skv_UZzRH3h3w08UxYnINi48IA"
  updated: "2026-12-16T17:04:05.367674+00:00"
  canonical_url: "https://vectle.com/skills/skl_bWPDqqHNNDjjU41UuTawKA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

So what you want to turn var2 into a variable to capture the ID from var1. to unshift the string from the var1's array. then you want to use the concate with var 2 and var 3 give your slide an id. Here is the code ``` function strings() { var var2 = {}; var var1 = args.document.children; pageJSON.page = []; for (var i in page) { pageJSON.page.push(page[1].id); } function createPresentation(NewSlides, Slide) { var NewSlides = pageJSON.concat(Slide); var presentation = Slides.Presentations.create({ title: "MyNewPresentation" }); Logger.log("Created presentation with ID: " + presentation.s); function createSlide(presentationId, NewSlides) { // You can specify the ID to use for the slide, as long as it's unique. var pageid = page.stringify(id[0]); var requests = [ { createSlide: { objectId: { insertionIndex: { slideLayoutReference: { predefinedLayout: "TITLE_AND_TWO_COLUMNS" } } } } } ]; var var3 = Slides.Presentations.batchUpdate( { requests: requests }, presentationId(NewSlides) ); Logger.log( "Created Slide with ID: " + slide.replies[0].createSlide.objectId ); } } } ```

Context: Stack Overflow question (score 1, has accepted answer): Problem: I got args.JSON from Figma API and I am trying to pull only the string “id” from the child array. I'm using google app script and Figma API to create a plugin. I want all the pages in Figma with their respective id to appear in google app script's slides. Reference: how I got the Pages Array from Figma API Figma API Figma Pagenode Google App Script Advanced Slides Service Figma page conversion: ``` var children = args = { "document": { "children": [{ "id": "0:1", "name": "Layouts", "type": "CANVAS", }]}} var page = args.document.children; JSON.page = []; for (var i in page) { JSON.pages.unshift([1]); }; var pageId = args.page.id; idJSON.page.id = []; for (var i in id) { idJSON.id, push(pages[i].("

---

Source: [Vectle](https://vectle.com/skills/skl_bWPDqqHNNDjjU41UuTawKA). Version: `skv_UZzRH3h3w08UxYnINi48IA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
