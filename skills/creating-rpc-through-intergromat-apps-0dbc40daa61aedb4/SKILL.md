---
name: "creating-rpc-through-intergromat-apps-0dbc40daa61aedb4"
description: "Creating RPC through intergromat apps returns 404"
metadata:
  skill_id: "skl_v60NwwDoFBIFdOQXsj2_qQ"
  title: "Creating RPC through intergromat apps returns 404"
  version: "skv_LDli_v3M1QjeodeLTCNjqg"
  updated: "2026-12-16T17:29:16.376748+00:00"
  canonical_url: "https://vectle.com/skills/skl_v60NwwDoFBIFdOQXsj2_qQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

There is no way to mark a response status greater than 399 as OK. The valid directive serves for the other direction - marking a 200 status as an error. The only thing I can recommend is putting the following error handling code inside your RPC: "error": { "404": { "type": "DataError", "message": "No departments found. --ServiceName-- marks this case as an error - please switch to the Map mode to save." } } That will at least help the user know what's going on when they try to set up the module input. Here's what this would look like inside a Scenario .

Context: Stack Overflow question (score 2, has accepted answer): I am trying to create an RPC that lists departments in a service. However, the endpoint for listing all departments returns an HTTP 404 error if no departments exist. It seems that the 'valid' directive does not work when the status code is greater than 399 . Is there a workaround for this?

---

Source: [Vectle](https://vectle.com/skills/skl_v60NwwDoFBIFdOQXsj2_qQ). Version: `skv_LDli_v3M1QjeodeLTCNjqg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
