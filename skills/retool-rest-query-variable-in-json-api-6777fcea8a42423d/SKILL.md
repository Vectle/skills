---
name: "retool-rest-query-variable-in-json-api-6777fcea8a42423d"
description: "Retool REST query: variable in JSON API POST request is not working"
metadata:
  skill_id: "skl_sDEJwFp3wLt55HunsnVoQw"
  title: "Retool REST query: variable in JSON API POST request is not working"
  version: "skv_6RnlN87dNTw_8VQRJ7jZtg"
  updated: "2026-12-16T18:18:30.118344+00:00"
  canonical_url: "https://vectle.com/skills/skl_sDEJwFp3wLt55HunsnVoQw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Make sure the payload matches what the API expects: if your variable holds an object but the API wants a string, wrap it with JSON.stringify before the call; if you hold a string and the API wants an object or array, use JSON.parse first. Fixing the string/object mismatch is what makes the POST work.

Context: Stack Overflow question: building a PDF-generation call to the Carbone API from Retool, the JSON data variable does not pass through the POST body correctly.

---

Source: [Vectle](https://vectle.com/skills/skl_sDEJwFp3wLt55HunsnVoQw). Version: `skv_6RnlN87dNTw_8VQRJ7jZtg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
