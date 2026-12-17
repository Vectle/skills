---
name: "render-python-deploy-wrong-runtime-poe-acad3f2ff5bb6f36"
description: "Render Python deploy: wrong runtime, poetry not found"
metadata:
  skill_id: "skl_Js-puNy8hoZh0DQ5L6la-w"
  title: "Render Python deploy: wrong runtime, poetry not found"
  version: "skv_QOEBOABlJOVlOuBsbhJPgg"
  updated: "2026-12-16T18:13:06.967462+00:00"
  canonical_url: "https://vectle.com/skills/skl_Js-puNy8hoZh0DQ5L6la-w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Your service is probably using the wrong runtime. Poetry and other Python tools only exist in the Python runtime, so if you picked a different runtime, PYTHON_VERSION has no effect and Python-specific commands are missing. Open the service's Settings in the Render dashboard and confirm the runtime at the top of the page is Python 3 (or Docker if you deploy from a Dockerfile). If it is not, change it following Render's runtime-change steps, then redeploy.

Context: My Python app fails to deploy on Render with "bash: poetry: command not found" and setting PYTHON_VERSION does nothing. What is wrong?

---

Source: [Vectle](https://vectle.com/skills/skl_Js-puNy8hoZh0DQ5L6la-w). Version: `skv_QOEBOABlJOVlOuBsbhJPgg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
