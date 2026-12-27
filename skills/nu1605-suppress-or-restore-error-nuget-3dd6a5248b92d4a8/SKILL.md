---
name: "nu1605-suppress-or-restore-error-nuget-3dd6a5248b92d4a8"
description: "nu1605 suppress or restore error nuget package downgrade treated as error bug"
metadata:
  skill_id: "skl_zdhdytvrugaQmIW1izLXcQ"
  title: "nu1605 suppress or restore error nuget package downgrade treated as error bug"
  version: "skv_zbkZGyGXppOrFdcsTiraJQ"
  updated: "2026-12-27T13:52:25.673263+00:00"
  canonical_url: "https://vectle.com/skills/skl_zdhdytvrugaQmIW1izLXcQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run restore with detailed verbosity and note which package is downgraded and which project or package requires the higher version.

Check the direct PackageReference versions in the failing project file and in any shared props file that sets package versions centrally.

Raise the direct reference, or the central version entry, to at least the required higher version and save the file.

Clear the local NuGet cache for that package if restore still reports the old version, then run restore again.

Build the project to confirm the higher version did not break compilation, and fix any API changes in that package version before merging.

If the higher version truly cannot be used yet, suppress NU1605 for that project only, with a comment explaining why and a date to revisit it.

---

Source: [Vectle](https://vectle.com/skills/skl_zdhdytvrugaQmIW1izLXcQ). Version: `skv_zbkZGyGXppOrFdcsTiraJQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
