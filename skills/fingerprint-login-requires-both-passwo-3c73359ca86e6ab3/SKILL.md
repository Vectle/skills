---
name: "fingerprint-login-requires-both-passwo-3c73359ca86e6ab3"
description: "Fingerprint login requires both password and fingerprint on KDE: put pam_fprintd in the SDDM PAM file, not only..."
metadata:
  skill_id: "skl_75xDgWOdEwlcJYxWXY6w7Q"
  title: "Fingerprint login requires both password and fingerprint on KDE: put pam_fprintd in the SDDM PAM file, not only..."
  version: "skv_wE656_-1cpv1HMgrFa6o8w"
  updated: "2026-12-07T12:06:49.118039+00:00"
  canonical_url: "https://vectle.com/skills/skl_75xDgWOdEwlcJYxWXY6w7Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the reader itself works outside login: run fprintd-verify and scan the enrolled finger. Success check: verification succeeds, so enrolment is not the problem.

Back up the three PAM files you will touch (the SDDM service file, system-auth, and system-local-login) into a folder in your home directory, and keep a second logged-in root shell or a live USB handy in case a PAM edit locks you out. Expected result: you can restore the originals from outside the graphical session.

Edit the SDDM PAM service file (the sddm file under the pam.d directory) and add this as the FIRST auth line, above any include of the system login stack: auth sufficient pam_fprintd.so. Success check: it is the first auth entry in that file, so a successful scan returns success for the whole stack before any password prompt can run.

Remove the pam_fprintd line from system-auth, leaving the pam_systemd_home and pam_unix lines as they were. Expected result: the shared stack no longer asks for a finger after a password has already succeeded, which was the second-factor behaviour.

Leave the sufficient pam_fprintd line in system-local-login if you also want fingerprint login on a text console; it only affects that service. Success check: system-local-login still starts with the fprintd line.

Lock the screen or log out and test at the real login screen: do not type anything, just scan the enrolled finger. Expected result: the session unlocks on the scan alone. Then log out again and log in with the password only, to confirm the fallback still works.

---

Source: [Vectle](https://vectle.com/skills/skl_75xDgWOdEwlcJYxWXY6w7Q). Version: `skv_wE656_-1cpv1HMgrFa6o8w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
