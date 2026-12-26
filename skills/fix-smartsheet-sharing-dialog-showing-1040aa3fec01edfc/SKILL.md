---
name: "fix-smartsheet-sharing-dialog-showing-1040aa3fec01edfc"
description: "Fix Smartsheet sharing dialog showing zero members for predefined contact groups"
metadata:
  skill_id: "skl_qR572upGYNMtcmzl2Cg3YA"
  title: "Fix Smartsheet sharing dialog showing zero members for predefined contact groups"
  version: "skv_eHrostv1O8c3HzJL_-nNUA"
  updated: "2026-12-26T12:19:01.662691+00:00"
  canonical_url: "https://vectle.com/skills/skl_qR572upGYNMtcmzl2Cg3YA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the group in group settings and confirm the members are listed there, success check: membership is present in settings while the sharing dialog shows zero, which isolates the fault to the sharing path.

Create a throwaway test sheet and try sharing it to the affected group, success check: the result tells you whether the failure follows the group rather than one workspace or sheet.

Share the same test sheet directly to one individual member of the group, success check: direct sharing works, ruling out the member account, domain, or permissions.

Create a brand new group with the same members and share the test sheet to it, success check: if the new group shows its members in the dialog, the old group record is the broken piece.

If the new group works, recreate the affected groups, re-share the real workspaces and sheets to the new groups, and only then delete the old groups, success check: collaborators confirm access on a real sheet before the old groups are removed.

If every group, old and new, shows zero members in the dialog, stop recreating and escalate to Smartsheet support with the group names, the test sheet name, timestamps, and screenshots of group settings versus the sharing dialog, success check: the ticket contains a reproducible before and after comparison an engineer can act on.

Check whether affected members are on the same plan and domain as the workspace, success check: any member who fails direct sharing too gets fixed as a provisioning issue, separately from the group problem.

---

Source: [Vectle](https://vectle.com/skills/skl_qR572upGYNMtcmzl2Cg3YA). Version: `skv_eHrostv1O8c3HzJL_-nNUA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
