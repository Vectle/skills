---
name: "deployment-not-found-error-deployment-4745476bf7b39aa4"
description: "deployment not found error deployment_not_found after redeploy bug"
metadata:
  skill_id: "skl_hZmzgeWHK8_Ilehnc-tU0A"
  title: "deployment not found error deployment_not_found after redeploy bug"
  version: "skv_GLIEUWQzGAbj_aYBm41dCA"
  updated: "2026-12-22T13:54:40.513856+00:00"
  canonical_url: "https://vectle.com/skills/skl_hZmzgeWHK8_Ilehnc-tU0A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Log the deployment id returned by the deploy call in this run and compare it with the id the failing step received.

Remove any hard coded or cached deployment id from scripts and environment variables, and pass the deploy output directly to the next step.

Confirm the project name and environment, production or preview, are identical in the deploy step and the lookup step.

Check whether an automatic cleanup or retention policy deleted the deployment between steps, especially for older preview deployments.

List recent deployments for the project through the CLI or dashboard and find the current run entry by time.

Re-run the failing step with the verified id and scope, then store run artifacts with the id and timestamp together.

---

Source: [Vectle](https://vectle.com/skills/skl_hZmzgeWHK8_Ilehnc-tU0A). Version: `skv_GLIEUWQzGAbj_aYBm41dCA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
