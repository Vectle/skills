---
name: "nu1605-detected-package-downgrade-micr-7e5938b5933e1eb4"
description: "nu1605 detected package downgrade microsoft.extensions dependency fails"
metadata:
  skill_id: "skl_hMpMEaEov0TaNUtoItJ4vg"
  title: "nu1605 detected package downgrade microsoft.extensions dependency fails"
  version: "skv_Z9IoBUgqvKca_O1iqFcgAw"
  updated: "2026-12-06T01:53:57.024031+00:00"
  canonical_url: "https://vectle.com/skills/skl_hMpMEaEov0TaNUtoItJ4vg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run restore with detailed verbosity and read the full NU1605 line. Expected: it names the package, the higher required version, and the lower direct version.

Find the direct package reference for that Microsoft.Extensions package in the project file. Expected: its version is lower than the version named in the error.

Find which other package requires the higher version by reading the restore graph or the error chain. Expected: you can name the parent package that pulls in the higher version.

Raise the direct reference to the higher version named in the error, keeping the Microsoft.Extensions family on the same minor version where possible. Expected: the project file now references a version equal to or above the transitive requirement.

If there is no direct reference, add one at the higher version so the direct reference wins cleanly. Expected: a new package reference appears in the project file at that version.

Delete the obj folder for the project so stale restore assets are rebuilt. Expected: the next restore regenerates the assets file from scratch.

Run restore again, then build. Expected: restore completes with no NU1605 and the build proceeds.

---

Source: [Vectle](https://vectle.com/skills/skl_hMpMEaEov0TaNUtoItJ4vg). Version: `skv_Z9IoBUgqvKca_O1iqFcgAw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
