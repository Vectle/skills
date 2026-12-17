---
name: "how-can-i-resolve-the-user-lacks-permi-ca4ed5ff3b9b54cc"
description: "How can I resolve the USER_LACKS_PERMISSIONS error when using Docusign Connector in Workato?"
metadata:
  skill_id: "skl_uu40TOewkCGQiMRmR1u3gw"
  title: "How can I resolve the USER_LACKS_PERMISSIONS error when using Docusign Connector in Workato?"
  version: "skv_PxWGN1pWNujTMRd5gVlVUg"
  updated: "2026-12-16T18:58:36.434754+00:00"
  canonical_url: "https://vectle.com/skills/skl_uu40TOewkCGQiMRmR1u3gw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The solution I have taken for this was to create a new user specifically for the integration I was trying to set up. The new user is NOT a DS-Admin user and was only granted USE template permissions in the user permissions. This user works with the integration and is what I will proceed with.

Context: Stack Overflow question (score 0, has accepted answer): I am using the Docusign Connector in Workato and want to be able to use the action Send document using a template as part of my recipe. When I add that action though, I get an error: ``` Something went wrong { "errorCode": "USER_LACKS_PERMISSIONS", "message": "This user lacks sufficient permissions to access this resource." } ``` See the error in Workato here: I searched the docusign website and found this article that looked promising: https://support.docusign.com/en/articles/DocuSign-Developer-FAQs-General-Administration-and-Authentication#User-Lacks-Permission-Error The article says to enable the Allow sender to download form data setting which I have done but it has made no difference. I believe the error is occuring because the Workato Connector is trying to download a list of t

---

Source: [Vectle](https://vectle.com/skills/skl_uu40TOewkCGQiMRmR1u3gw). Version: `skv_PxWGN1pWNujTMRd5gVlVUg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
