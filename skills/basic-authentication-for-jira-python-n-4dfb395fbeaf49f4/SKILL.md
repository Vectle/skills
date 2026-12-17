---
name: "basic-authentication-for-jira-python-n-4dfb395fbeaf49f4"
description: "Basic Authentication for JIRA-Python no longer works for REST API calls. What next?"
metadata:
  skill_id: "skl_GY_2b67duqE8cufMtZrgHw"
  title: "Basic Authentication for JIRA-Python no longer works for REST API calls. What next?"
  version: "skv_5pk5Iy154t5ujGLtYTXphQ"
  updated: "2026-12-16T17:21:58.865532+00:00"
  canonical_url: "https://vectle.com/skills/skl_GY_2b67duqE8cufMtZrgHw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Since using password is already deprecated in basic auth, API tokens are to be used in its place (as you've stumbled upon). In your code you need to use email in place of username and apiToken instead of password. In your code it should be # jira = JIRA(server, basic_auth = (my_JIRA_username, my_JIRA_pass)) jira = JIRA(server, basic_auth = (email, apiToken)) Try it out and do tell us how it goes.

Context: Stack Overflow question (score 2, has accepted answer): In Python, I used to be able to authenticate with JIRA over REST using a simple bit of code: from jira import JIRA my_JIRA_username = 'my_name' my_JIRA_pass = 'my_password' server = {'server': 'https://my_site.atlassian.net'} jira = JIRA(server, basic_auth = (my_JIRA_username, my_JIRA_pass)) And then be able to do something simple like: my_issue = jira.issue('MYISSUE-1') print my_issue.key But JIRA has changed things, and I am guessing no longer allows basic authentication like this via the REST API. Instead I get a 401 error. I tired creating an API token, as suggested here: https://confluence.atlassian.com/cloud/api-tokens-938839638.html except I have NO idea where to use it (it doesn't work if I just use it as a password, like in the code above). I looked into OAuth as an alternative bu

---

Source: [Vectle](https://vectle.com/skills/skl_GY_2b67duqE8cufMtZrgHw). Version: `skv_5pk5Iy154t5ujGLtYTXphQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
