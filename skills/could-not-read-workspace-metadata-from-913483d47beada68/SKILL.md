---
name: "could-not-read-workspace-metadata-from-913483d47beada68"
description: "could not read workspace metadata from error after gradle upgrade fails"
metadata:
  skill_id: "skl_OLNKIoRl7P6kagUbTqjfMA"
  title: "could not read workspace metadata from error after gradle upgrade fails"
  version: "skv_qol1Uy-si0cdvXOwHV_uaA"
  updated: "2026-12-25T01:53:07.63393+00:00"
  canonical_url: "https://vectle.com/skills/skl_OLNKIoRl7P6kagUbTqjfMA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note the Gradle version before and after the upgrade from the wrapper properties file.

Stop all Gradle daemons with the gradlew stop command for the project.

Delete the project level .gradle folder, which holds workspace metadata, file hashes, and task history for that project.

If the error persists, delete the version specific daemon and caches folders for the old version inside the gradle user home caches directory.

Run the build again with the gradlew build command and watch the initialisation phase.

If one subproject still fails, check it for a checked in or read only metadata file and remove generated output folders inside that subproject, then rebuild.

Commit nothing from the regenerated folders; confirm they are covered by your ignore rules.

---

Source: [Vectle](https://vectle.com/skills/skl_OLNKIoRl7P6kagUbTqjfMA). Version: `skv_qol1Uy-si0cdvXOwHV_uaA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
