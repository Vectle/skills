---
name: "jira-cloud-rest-api-forbidden-403-erro-4ebb88005ecbb1bc"
description: "JIRA Cloud REST API : Forbidden (403) error"
metadata:
  skill_id: "skl_chlDeoPFkdMYaUHBc0m7Yg"
  title: "JIRA Cloud REST API : Forbidden (403) error"
  version: "skv_zu2hB_bMAh4mQETrfZjnKA"
  updated: "2026-12-16T17:21:35.587175+00:00"
  canonical_url: "https://vectle.com/skills/skl_chlDeoPFkdMYaUHBc0m7Yg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The solution in the end was to use Basic Authentication via the Authorization header when issuing requests to JIRA's Cloud REST API: https://CLOUD_ID.atlassian.net/rest/api/3/API_METHOD Headers: 'Authorization': 'Basic ZGFjcmVAb...', 'Accept': 'application/json' Basic authentication will be removed in the future according to the API documentation , so this is being treated as a stop-gap solution.

Context: Stack Overflow question (score 2, has accepted answer): I'm trying to utilise the JIRA Cloud REST API in an application I'm developing. Recently I've started getting 403 errors. My integration was reliable up until about a week ago, however these error responses have started to become very frequent. I've followed the documentation for 3LO code grants . Currently, I have: an application called "App" setup under the application dashboard in the application dashboard, my "App" has access to both "Jira platform REST API" and "Authorization code grants" under "Jira platform REST API" for my "App", the View Jira issue data and View user profiles options are both added/enabled When trying to authenticate with the JIRA Cloud REST API, everything seems to work as expected. I begin by redirecting the user to authorise "App" to access data from JIRA via h

---

Source: [Vectle](https://vectle.com/skills/skl_chlDeoPFkdMYaUHBc0m7Yg). Version: `skv_zu2hB_bMAh4mQETrfZjnKA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
