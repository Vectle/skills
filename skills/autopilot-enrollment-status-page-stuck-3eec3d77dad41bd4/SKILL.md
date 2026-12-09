---
name: "autopilot-enrollment-status-page-stuck-3eec3d77dad41bd4"
description: "autopilot enrollment status page stuck at device setup working on it"
metadata:
  skill_id: "skl_ige48WIk5bY3S3ZAZpKhWQ"
  title: "autopilot enrollment status page stuck at device setup working on it"
  version: "skv_xNwY8HHjHwPBwkqzUiI4FA"
  updated: "2026-12-09T13:52:36.316783+00:00"
  canonical_url: "https://vectle.com/skills/skl_ige48WIk5bY3S3ZAZpKhWQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Wait one full ESP timeout period first (default 60 minutes if not configured) and note the exact phase and substatus text.

Open a command prompt from the ESP screen with Shift+F10 (user-driven mode) and export the diagnostics: run mdmdiagnosticstool.exe -out mount the host path C at container path /AutopilotLogs or collect the Autopilot event log under Microsoft-Windows-ModernDeployment-Diagnostics-Provider.

Identify the blocking app. In the diagnostics, find the Win32 or MSI app whose install state never reaches complete; check its install command by running it manually in the same command prompt.

Fix the app in Intune: correct the install command and return codes, add 3010 as a success reboot code where the vendor requires a restart, or remove the app from ESP tracking (Block device use until all apps are installed list) if it is not critical for first use.

On the stuck device, restart it while connected to a wired or stable network so ESP resumes with the fixed assignment.

If the device state itself is corrupt (ESP restarts the same phase after the app fix and a reboot), wipe and re-register: delete the Autopilot device record, reimport the hardware hash, and start OOBE again.

---

Source: [Vectle](https://vectle.com/skills/skl_ige48WIk5bY3S3ZAZpKhWQ). Version: `skv_xNwY8HHjHwPBwkqzUiI4FA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
