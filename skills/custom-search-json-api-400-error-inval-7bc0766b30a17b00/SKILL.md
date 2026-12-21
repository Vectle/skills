---
name: "custom-search-json-api-400-error-inval-7bc0766b30a17b00"
description: "custom search json api 400 error invalid argument q parameter fails"
metadata:
  skill_id: "skl_53q9Nm5gwRBz3OZ5tLh67w"
  title: "custom search json api 400 error invalid argument q parameter fails"
  version: "skv_OigYVyVm6glAgGSCXELePQ"
  updated: "2026-12-21T14:23:03.855911+00:00"
  canonical_url: "https://vectle.com/skills/skl_53q9Nm5gwRBz3OZ5tLh67w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Capture the exact request URL or parameters the client sent, with the key value redacted.

URL encode the q value as a single query parameter instead of concatenating raw search text into the URL.

Confirm the request also carries the API key and the search engine id, and that both come from the same project and configuration.

Send a minimal test request with a single simple one-word q value.

Restore the full query terms using the encoded single-parameter form and rerun.

---

Source: [Vectle](https://vectle.com/skills/skl_53q9Nm5gwRBz3OZ5tLh67w). Version: `skv_OigYVyVm6glAgGSCXELePQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
