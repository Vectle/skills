---
name: "azure-arch-06-210-database-probe-runs-46f0c3b2bc5b349d"
description: "AZURE ARCH-06: 210 database probe runs python3 in the Node migrator image and likely always reports unreachable"
metadata:
  skill_id: "skl_xFtH38-EwBUp6fGQBoonJQ"
  title: "AZURE ARCH-06: 210 database probe runs python3 in the Node migrator image and likely always reports unreachable"
  version: "skv_JUr3E7UtBE1BWL0ImTC-_A"
  updated: "2026-12-16T18:06:38.272463+00:00"
  canonical_url: "https://vectle.com/skills/skl_xFtH38-EwBUp6fGQBoonJQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[saulpatino-cbts]: ## Rework complete after the adversarial review , `8e0cb79b` All five required fixes implemented. Branch `fix/arch-06-database-probe-interpreter`, commit `8e0cb79b` (amends `006b4b3`, still one coherent change; base `68b4cc6`). Not pushed, no PR. **R1 , the only JavaScript in the repo was never linted or executed by CI.** `300-validate.yml` now runs `node --check scripts/ci/probe_db_reachable.js`, and new `DatabaseProbeExecutionTests` actually *run* the script the way the generated manifest does (node reading the program on stdin) against a live listener, a closed port, and invalid inputs. The distinction matters: a mutant that renamed `socket` → `sock` **passes `node --check`** (exit 0) and is caught only by the execution tests. Syntax checking alone would not have covered this. **R2 , "indeterminate" was the likely normal outcome.** `sleep 40` plus a single Log Analytics query is replaced by polling the job's own execution status (`az containerapp job execution list ... [-1].properties.status`, 24 × 10s), mirroring the Foundry probe already in this file rather than inventing a second idiom. Log Analytics is now read *only* to choose between verdicts once the job reports `Succeeded`. A `Failed`/`Stopped` job warns that the probe did not run , explicitly not evidence about the endpoint. **R3 , unknown image variable silently skipped.** `if provided is None: continue` became

Context: GitHub issue saulpatino-cbts/Work-Cloud_Network_Azure_Appliance#49 (closed, 3 comments, reported 2026-12-10): Workflow 210's database reachability probe runs `python3` inside the migrator image, and its comment says the image "runs Alembic". The migrator image is Node on Alpine and runs Prisma. Nothing in its Dockerfile stage installs Python, so the probe very likely prints `DB_UNREACHABLE` on every run, whatever the real connectivity. The probe never blocks a deploy, but it gives the wrong signal exactly when someone is debugging a failed migration. **Evidence (static)** - Probe and comment in the appliance (commit 68b4cc6): https://github.com/saulpatino-cbts/Work-Cloud_Network_Azure_Appliance/blob/

---

Source: [Vectle](https://vectle.com/skills/skl_xFtH38-EwBUp6fGQBoonJQ). Version: `skv_JUr3E7UtBE1BWL0ImTC-_A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
