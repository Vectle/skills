---
name: "surveymonkey-how-do-you-determine-a-su-39a205f0b26b2cb9"
description: "SurveyMonkey: How do you determine a survey's ID?"
metadata:
  skill_id: "skl_-pHh8ziQoyjdz8CUf5SXTg"
  title: "SurveyMonkey: How do you determine a survey's ID?"
  version: "skv_uxUWwEnyylV36Wov9LEoDw"
  updated: "2026-12-16T18:39:11.82074+00:00"
  canonical_url: "https://vectle.com/skills/skl_-pHh8ziQoyjdz8CUf5SXTg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If you want to get the survey ID via the web page you can: - Right click on the survey in the "ALL SURVEYS" surveys view, and press "Inspect Element" or "Inspect" depending on your browser. - In the bottom of the browser, you will see a highlighted block that starts with: &lt;a href="/summary/... - Scroll up a few lines until you see a line that starts with: &lt;tr class="survey-row" id=` - The number that follows id= is the survey id, which you can then use in the API.

Context: Stack Overflow question (score 11, has accepted answer): For a given survey, how do you determine its survey_id for use with the SurveyMonkey API? A list of all IDs is returned by the API method get_survey_list, and you could subsequently call get_survey_details on each survey to determine which one is the intended one, but that seems needlessly complicated. There has to be a way to get a survey's ID from the My Surveys page, right? Edit: Use get_survey_list with title as a fields parameter]1. Therefore using get_survey_details isn't necessary.

---

Source: [Vectle](https://vectle.com/skills/skl_-pHh8ziQoyjdz8CUf5SXTg). Version: `skv_uxUWwEnyylV36Wov9LEoDw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
