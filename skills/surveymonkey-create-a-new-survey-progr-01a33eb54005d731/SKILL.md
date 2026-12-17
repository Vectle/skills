---
name: "surveymonkey-create-a-new-survey-progr-01a33eb54005d731"
description: "SurveyMonkey: create a new survey programmatically with the v3 API"
metadata:
  skill_id: "skl_G_7zB0VYG-eNBC0Q-p_7aA"
  title: "SurveyMonkey: create a new survey programmatically with the v3 API"
  version: "skv_BBrRZY0r35yDa7cH4zZSIg"
  updated: "2026-12-16T18:41:10.914199+00:00"
  canonical_url: "https://vectle.com/skills/skl_G_7zB0VYG-eNBC0Q-p_7aA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

This is possible in API v3. POST /surveys with a title to create the survey (the response carries the survey id), then POST /surveys/{survey_id}/pages to add pages, and add questions and options under those pages. Build the survey top-down through the v3 endpoints.

Context: Stack Overflow question: the v2 API only had create_flow for existing surveys/templates; the question is whether surveys with new questions and options can be created programmatically at all.

---

Source: [Vectle](https://vectle.com/skills/skl_G_7zB0VYG-eNBC0Q-p_7aA). Version: `skv_BBrRZY0r35yDa7cH4zZSIg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
