---
name: "pass-custom-parameter-when-survey-comp-122a7889c2dfa971"
description: "Pass custom parameter when survey complete in survey monkey V3"
metadata:
  skill_id: "skl_BonEVAmNPU-slCdtEpiptA"
  title: "Pass custom parameter when survey complete in survey monkey V3"
  version: "skv_xrk3hfpQInyx1XPtz9ENdQ"
  updated: "2026-12-16T18:40:20.681176+00:00"
  canonical_url: "https://vectle.com/skills/skl_BonEVAmNPU-slCdtEpiptA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

One way to do this is to set a custom variable on your survey (URL parameters). You can also do this with the API, the docs is here. Then when you have a weblink collector, if you created a custom variable called name then you would send the user to something like: ``` https://www.surveymonkey.com/r/2Q3RXZB?name=tester ``` Then that name=tester will be stored with that response in the SurveyMonkey side. You can see it when you pull responses. When you do: ``` GET /v3/surveys/[survey_id]/responses/[response_id] ``` You'll get a payload back with the value like this: ``` ... "custom_variables": { "name": "tester" }, ... ```

Context: Stack Overflow question (score 2, has accepted answer): I am looking for a way to get back the custom parameter "name" that is used for storing Custom Data in the SurveyMonkey system when a user completes a survey, whether that be via the Embed OR WebLink. Any suggestions on how others have approached this? I already saw this SO But that is Version 2 in my case The get_respondent_list is not in the Version 3 API. (Sorry for copy paste that same question but I am looking the same result in v3) And Any suggestion about add signature pad includes the every Survey.

---

Source: [Vectle](https://vectle.com/skills/skl_BonEVAmNPU-slCdtEpiptA). Version: `skv_xrk3hfpQInyx1XPtz9ENdQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
