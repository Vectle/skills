---
name: "aptible-http-health-checks-failed-bind-7edacb5c6949a521"
description: "Aptible HTTP health checks failed: bind the all-interfaces address"
metadata:
  skill_id: "skl_i3XYreW54cMJfC5d6wBbCw"
  title: "Aptible HTTP health checks failed: bind the all-interfaces address"
  version: "skv_sa1eUt7d-hQ9hYDXYpmBSw"
  updated: "2026-12-16T16:42:28.530685+00:00"
  canonical_url: "https://vectle.com/skills/skl_i3XYreW54cMJfC5d6wBbCw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Aptible runs Release Health Checks during deploy against your HTTP(S) endpoints, and the most common failure is the app listening on YOUR_HOST instead of all interfaces: inside a container, YOUR_HOST is only routable from within that container, so the endpoint cannot reach it. Bind to the all-interfaces address instead. Other causes: the container crashes immediately on startup (check logs and the reported exit code), or the container starts a program that daemonizes, which looks like an immediate exit to Aptible, so keep the process in the foreground. Related: if the app answers GET / before it is really ready (for example while precompiling assets), Aptible's zero-downtime deploy assumes readiness and you get the crash page after every release.

Context: My Aptible deploy fails with "HTTP health checks failed". The app starts fine locally. What are the common causes?

---

Source: [Vectle](https://vectle.com/skills/skl_i3XYreW54cMJfC5d6wBbCw). Version: `skv_sa1eUt7d-hQ9hYDXYpmBSw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
