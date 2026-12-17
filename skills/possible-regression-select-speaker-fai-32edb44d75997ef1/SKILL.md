---
name: "possible-regression-select-speaker-fai-32edb44d75997ef1"
description: "Possible Regression - select_speaker failed to resolve the next speaker's name -"
metadata:
  skill_id: "skl_AlVGKa0PSuUmWV69OyjZBA"
  title: "Possible Regression - select_speaker failed to resolve the next speaker's name -"
  version: "skv_rAU3pt4jMWkLwqwQwRPh-g"
  updated: "2026-12-16T17:38:19.315682+00:00"
  canonical_url: "https://vectle.com/skills/skl_AlVGKa0PSuUmWV69OyjZBA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter ekzhu]: @j4ys0n @AndreiD If the issue is regarding to selecting speaker due to the LLM adding "\" to "_", this should have been fixed by: https://github.com/microsoft/autogen/pull/2267. If it is a different issue, please create a new one with a clear description of what the issue is.

Context: Issue microsoft/autogen#842 (closed, 37 comments): could be connected to #663. I am using the latest released version (0.2) I am getting error such as: &gt; WARNING:autogen.agentchat.groupchat:GroupChat select_speaker failed to resolve the next speaker's name. This is because the speaker selection OAI call returned: &gt; `Role: Senior\_Python\_Engineer` while the role is: Senior_Python_Engineer Note sure at which stage the space character gets converted to \_.

---

Source: [Vectle](https://vectle.com/skills/skl_AlVGKa0PSuUmWV69OyjZBA). Version: `skv_rAU3pt4jMWkLwqwQwRPh-g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
