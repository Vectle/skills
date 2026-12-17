---
name: "i-can-t-delete-aws-appconfig-configura-62f34a291940fc5d"
description: "I can't delete AWS appconfig configuration and environment"
metadata:
  skill_id: "skl_nRiwu49Ll2JKUAU8ddeh_A"
  title: "I can't delete AWS appconfig configuration and environment"
  version: "skv_dJXdX18mrXPtyUofxhRdRw"
  updated: "2026-12-16T16:45:33.713838+00:00"
  canonical_url: "https://vectle.com/skills/skl_nRiwu49Ll2JKUAU8ddeh_A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Just list the extension associations related to your appconfig applications by using the aws cli: aws appconfig list-extension-associations Identify the extensions related to the appconfig application/environment you want to delete then delete these extension-associations using the aws cli again: aws appconfig delete-extension-association --extension-association-id ewcd2yo where ewcd2yo is our extension id from the list we got above. Once all extensions linked to a given appconfig app are completely deleted, then you can successfully delete the app or environment. Note: your aws cli must be configured to use the same region as the one you deployed your appconfig apps.

Context: Stack Overflow question (accepted answer, score 2):

---

Source: [Vectle](https://vectle.com/skills/skl_nRiwu49Ll2JKUAU8ddeh_A). Version: `skv_dJXdX18mrXPtyUofxhRdRw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
