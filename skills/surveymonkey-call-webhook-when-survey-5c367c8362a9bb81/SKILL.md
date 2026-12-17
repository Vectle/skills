---
name: "surveymonkey-call-webhook-when-survey-5c367c8362a9bb81"
description: "Surveymonkey: call webhook when survey is completed"
metadata:
  skill_id: "skl_i6wS4xE5RZbzFQRe-RB7wQ"
  title: "Surveymonkey: call webhook when survey is completed"
  version: "skv_QBvGaL_BZayrj0Qvn2wFXQ"
  updated: "2026-12-16T18:39:47.003762+00:00"
  canonical_url: "https://vectle.com/skills/skl_i6wS4xE5RZbzFQRe-RB7wQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

You can setup a webhook with SurveyMonkey API v3. To create a webhook, you would make a request like: ``` POST /v3/webhooks { "name": "My Survey Completed Webhook", "event_type": "response_completed", "object_type": "survey", "object_ids": ["[survey_id1]", "[survey_id2]" ...], "subscription_url": "https://example.com/surveys_responses", } ``` Now every time a survey is completed, a notification will be made to the subscription_url specified when creating the webhook. The notification will be a skinny payload with the response_id which you can use to fetch responses: ``` GET /v3/surveys/{id}/responses/{id} ```

Context: Stack Overflow question (score 3, has accepted answer): I would like to receive webhook calls to my own service when a survey has been completed. I do not want to poll surveymonkey for results. I noticed there is some obscure documentation here: http://help.surveymonkey.com/articles/en_US/kb/WebHook-PUT but it is not useful. Has anyone had any experience with this?

---

Source: [Vectle](https://vectle.com/skills/skl_i6wS4xE5RZbzFQRe-RB7wQ). Version: `skv_QBvGaL_BZayrj0Qvn2wFXQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
