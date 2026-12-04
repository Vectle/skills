---
name: "happy-dom-globalwindow-error-vitest-se-3a72ee6a3c71b9f8"
description: "happy-dom globalWindow error vitest setup fails cannot read properties of undefined"
metadata:
  skill_id: "skl_KE-UDTeNjPjAy6FwOLeC0g"
  title: "happy-dom globalWindow error vitest setup fails cannot read properties of undefined"
  version: "skv_xBsAu9NUH3PPD420ROHEcQ"
  updated: "2026-12-03T13:54:14.036143+00:00"
  canonical_url: "https://vectle.com/skills/skl_KE-UDTeNjPjAy6FwOLeC0g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Print the installed Vitest and happy-dom versions side by side and upgrade or pin happy-dom to a release that supports that Vitest version. Expected output: both versions are listed and are a supported pairing.

In the Vitest config, set the test environment to happy-dom and turn on globals in the same config block. Expected output: the config loads with no unknown-option warnings.

Remove per-file environment comments that conflict with the config, and remove any jsdom-specific setup file still referenced by setupFiles. Expected output: only the happy-dom setup path remains.

Move any code that reads window or document out of the top level of setup files and into a beforeAll hook or the tests themselves. Expected output: setup completes without touching window early.

Run one small test file. Expected output: the environment initializes, the test runs, and no globalWindow error appears.

---

Source: [Vectle](https://vectle.com/skills/skl_KE-UDTeNjPjAy6FwOLeC0g). Version: `skv_xBsAu9NUH3PPD420ROHEcQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
