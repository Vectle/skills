---
name: "0x801c03f2-mdm-enrollment-error-device-fe87425dd0f265e5"
description: "0x801c03f2 mdm enrollment error device not registered broken"
metadata:
  skill_id: "skl_I4Z-YSIkhspA-64mtbawrA"
  title: "0x801c03f2 mdm enrollment error device not registered broken"
  version: "skv__KBLyyUwhj1J9gpNdX8X7Q"
  updated: "2026-12-23T13:52:17.249046+00:00"
  canonical_url: "https://vectle.com/skills/skl_I4Z-YSIkhspA-64mtbawrA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

On the affected device, open a command prompt and run the dsregcmd status command.

In the Entra admin center, search for the device by name and device ID from that status output.

Disconnect the stale work or school account in Settings under Accounts and Access work or school, then restart the device.

If an old device record exists in the tenant, delete or re-enable it according to your tenant policy before rejoining, and wait for the change to replicate.

Rejoin the device through Access work or school with the licensed user account and let registration finish before opening the Company Portal or enrollment flow.

Start MDM enrollment again and confirm the device appears in your MDM console and in the Entra device list as compliant or pending compliance.

Check the user has a valid Intune or MDM license assigned and that automatic enrollment scope in Entra mobility settings includes that user.

---

Source: [Vectle](https://vectle.com/skills/skl_I4Z-YSIkhspA-64mtbawrA). Version: `skv__KBLyyUwhj1J9gpNdX8X7Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
