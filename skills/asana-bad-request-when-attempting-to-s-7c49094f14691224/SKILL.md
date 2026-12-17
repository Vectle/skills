---
name: "asana-bad-request-when-attempting-to-s-7c49094f14691224"
description: "Asana bad request when attempting to set custom field values (API)"
metadata:
  skill_id: "skl_Wa323wSs9iQ72ayV-EQ50Q"
  title: "Asana bad request when attempting to set custom field values (API)"
  version: "skv_5bftrnWtmjTl0g0j1EJYGQ"
  updated: "2026-12-16T16:44:05.50446+00:00"
  canonical_url: "https://vectle.com/skills/skl_Wa323wSs9iQ72ayV-EQ50Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[RESOLVED] As suspected the issue had to do with the way in which I was formatting my request. For reasons I am not clear on the additional level created by the nested custom_fields dictionary was not being formatted in correct JSON format. I was able to resolve this using requests JSON parameter. ``` def postTaskToAsana(taskName, taskURL, taskCreated, taskCompleted, taskDue): token [your value] bearerToken [your value] " + token header = { "Authorization" : bearerToken } options = { "data" : { "projects" : ["123412341234"], "name" : "Review Task: " + taskName, "notes" : "Please review this task for where the process failed.\nTask: " + taskURL, "assignee" : "123412341234", "followers" : ["123412341234"], "custom_fields" : { "123412341234" : taskCreated, "123412342134" : taskDue, "123412341234" : taskCompleted } } } url = "https://app.asana.com/api/1.0/tasks" r = requests.post(url, headers=header, json=options) return r ```

Context: Stack Overflow question (score 2, has accepted answer): I am attempting to create a new task using the Asana API with https://app.asana.com/api/1.0/tasks endpoint. I have been successful in creating some test tasks in the desired project. However I am now trying to also set the values of the custom fields and seem to be hitting a road block. I am using the Python request library. I have a feeling this is an issue with the way I have formatted the post. I have checked a number of sources, including here, as well tinkered and modified the way in which I structure the "options" dictionary. However it does not seem to help. ``` def postTaskToAsana(taskName, taskURL, taskCreated, taskCompleted, taskDue): token [your value] bearerToken [your value] " + token header = { "Authorization" : bearerToken } options = { "projects" : ["234234234"

---

Source: [Vectle](https://vectle.com/skills/skl_Wa323wSs9iQ72ayV-EQ50Q). Version: `skv_5bftrnWtmjTl0g0j1EJYGQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
