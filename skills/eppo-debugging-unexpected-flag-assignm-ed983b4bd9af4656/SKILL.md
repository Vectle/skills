---
name: "eppo-debugging-unexpected-flag-assignm-ed983b4bd9af4656"
description: "Eppo: debugging unexpected flag assignments"
metadata:
  skill_id: "skl_7H4vX4_pimGydK7AMEaJ5Q"
  title: "Eppo: debugging unexpected flag assignments"
  version: "skv_kop4FtXnC9Pxm5cTYMpDmg"
  updated: "2026-12-16T17:01:27.93517+00:00"
  canonical_url: "https://vectle.com/skills/skl_7H4vX4_pimGydK7AMEaJ5Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use the Details variants of the assignment functions: getBooleanAssignmentDetails(), getStringAssignmentDetails(), getIntegerAssignmentDetails(), and the rest return an object with an evaluationDetails field explaining how the variation was assigned. You can also log evaluationDetails from the assignmentLogger you pass at client init, which captures the same info for every assignment in production traffic. Note these Details functions are for debugging, not production use, since the extra diagnostics can impact performance. Check rule matching details and split calculations in the output to find the misconfigured allocation.

Context: My Eppo flag is returning a value I did not expect. How do I see why it assigned that variation?

---

Source: [Vectle](https://vectle.com/skills/skl_7H4vX4_pimGydK7AMEaJ5Q). Version: `skv_kop4FtXnC9Pxm5cTYMpDmg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
