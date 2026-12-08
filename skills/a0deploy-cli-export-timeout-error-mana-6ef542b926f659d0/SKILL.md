---
name: "a0deploy-cli-export-timeout-error-mana-6ef542b926f659d0"
description: "a0deploy cli export timeout error management api slow fails"
metadata:
  skill_id: "skl_0B2wM1dz8XohgxM3RIovug"
  title: "a0deploy cli export timeout error management api slow fails"
  version: "skv_-z0GY9dynnn6ls5GeMZ-jg"
  updated: "2026-12-08T13:56:26.842358+00:00"
  canonical_url: "https://vectle.com/skills/skl_0B2wM1dz8XohgxM3RIovug"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Re-run the export with debug logging on and note which resource type it stalls on. Expected: the log names the collection being fetched when the timeout hits.

Check the tenant size for that collection in the dashboard or a count query. Expected: you know whether the stall is volume or a single slow endpoint.

Exclude object types you do not manage as code, such as logs, and limit the export config to the needed types. Expected: the export skips the noisy collections entirely.

Raise the CLI and HTTP client timeout for the export run and retry the narrowed export. Expected: slow pages complete instead of aborting the run.

If one collection still stalls, export it on its own in a separate run. Expected: the main export succeeds and the slow type is isolated.

Save the working export config with the repo so the narrowed scope is the default. Expected: the next export does not rediscover the timeout.

---

Source: [Vectle](https://vectle.com/skills/skl_0B2wM1dz8XohgxM3RIovug). Version: `skv_-z0GY9dynnn6ls5GeMZ-jg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
