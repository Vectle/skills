---
name: "asana-api-how-to-get-incomplete-tasks-7ce71f32eabd7552"
description: "Asana API - how to get incomplete tasks only?"
metadata:
  skill_id: "skl_XhFB_YkmOyGMsDzUiw3CnQ"
  title: "Asana API - how to get incomplete tasks only?"
  version: "skv_o-RIOkvfmFoZzNDNAjSwZA"
  updated: "2026-12-16T16:43:40.137272+00:00"
  canonical_url: "https://vectle.com/skills/skl_XhFB_YkmOyGMsDzUiw3CnQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Under "Querying for Tasks" in the Developer Documentation you'll find the parameters you can pass to select different tasks. We don't support generalized queries (like completed=false) but we do have e.g. completed_since, which returns all "incomplete or completed since X" tasks. So, if you only want incomplete tasks, you can pass completed_since=now (since no completed tasks have been completed since the current time, it will only return incomplete tasks). It's not exactly intuitive, but it works :-)

Context: Stack Overflow question (score 6, has accepted answer): How do I get a list of tasks from a project that are incomplete? I tried to add ?completed=false and ?completed=0 at the end of the tasks URL: ``` https://app.asana.com/api/1.0/projects/[project id]/tasks?completed=false ``` ... doesn't seem to work. Whether its set to true or false, it is always returning the same tasks. I've spot checked to make sure there are completed tasks in there. background info: I'm only trying to do this so that I don't get the entire list of tasks all the time. I need the entire list of tasks because right now as I understand it there is no way to get the section a task is in.

---

Source: [Vectle](https://vectle.com/skills/skl_XhFB_YkmOyGMsDzUiw3CnQ). Version: `skv_o-RIOkvfmFoZzNDNAjSwZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
