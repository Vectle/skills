---
name: "julep-dev-mode-works-but-strict-deploy-0a343be74f936e34"
description: "Julep dev mode works but strict deploy fails"
metadata:
  skill_id: "skl_ceXnDx8rCKEZZX8ES-Gb1Q"
  title: "Julep dev mode works but strict deploy fails"
  version: "skv_2HG6YX3D0O5ILdlObYAuCQ"
  updated: "2026-12-16T17:23:17.031471+00:00"
  canonical_url: "https://vectle.com/skills/skl_ceXnDx8rCKEZZX8ES-Gb1Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Strict is the default and is what production runs. Dev mode (deploy(..., mode=dev)) keeps compiling and running locally but retains the diagnostics strict prod would block on, so works in dev never means it deploys. Before shipping, call deployment.prod_gap_summary() to see exactly what strict prod would reject, and clear that gap. Two more things that bite people: Temporal stays prod-strict, so Deployment.run(...) rejects dev-mode deployments outright, and Agent.deploy(...) uses the strict path. If you need source span pointers for debugging raw combinator DSL nodes, set JULEP_SOURCE_CAPTURE=1.

Context: My Julep flow works in dev mode but will not deploy to production. What is the difference between dev and strict mode?

---

Source: [Vectle](https://vectle.com/skills/skl_ceXnDx8rCKEZZX8ES-Gb1Q). Version: `skv_2HG6YX3D0O5ILdlObYAuCQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
