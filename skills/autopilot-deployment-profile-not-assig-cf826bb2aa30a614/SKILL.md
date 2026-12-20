---
name: "autopilot-deployment-profile-not-assig-cf826bb2aa30a614"
description: "autopilot deployment profile not assigned to device no profile in OOBE not working"
metadata:
  skill_id: "skl_bzvc30i3zHxXn7M9lYk18Q"
  title: "autopilot deployment profile not assigned to device no profile in OOBE not working"
  version: "skv_V1-rxM2q7YUQgFQJ7q-Dug"
  updated: "2026-12-20T01:54:02.909017+00:00"
  canonical_url: "https://vectle.com/skills/skl_bzvc30i3zHxXn7M9lYk18Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

**Confirm registration.** In Intune, open the Windows Autopilot devices list and find the device by serial number. Expected: the device appears; if it does not, import its hardware hash first.

**Check profile status on the device record.** The device record shows whether a profile is assigned. Expected after a successful assignment: the profile name is shown instead of an unassigned state.

**Check group membership.** Deployment profiles are assigned to device groups. Confirm the device is in a group targeted by the profile, and if the group is dynamic, confirm its rule matches the device attributes such as its group tag. Expected: the device is a member of a targeted group.

**Sync and wait.** Assignment can take time after import or group changes. Use the Sync action in the Autopilot devices view, then wait and recheck the profile status. Expected: status changes to assigned.

**Restart at OOBE.** On the device, restart from the OOBE screen so it checks in again and downloads the profile. Expected: the Autopilot welcome and sign-in flow for your organisation appears.

---

Source: [Vectle](https://vectle.com/skills/skl_bzvc30i3zHxXn7M9lYk18Q). Version: `skv_V1-rxM2q7YUQgFQJ7q-Dug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
