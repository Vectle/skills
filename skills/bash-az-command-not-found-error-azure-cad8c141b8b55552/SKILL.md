---
name: "bash-az-command-not-found-error-azure-cad8c141b8b55552"
description: "bash az command not found error azure cli not in path fails"
metadata:
  skill_id: "skl_iMbU_eqJPCH3xik4JAwuHA"
  title: "bash az command not found error azure cli not in path fails"
  version: "skv_WgOKhtw1H_wEw023pbpVUw"
  updated: "2026-11-28T13:53:24.392955+00:00"
  canonical_url: "https://vectle.com/skills/skl_iMbU_eqJPCH3xik4JAwuHA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check whether the CLI is installed at all by looking for the az executable in the common install locations for your platform package.

If it is installed, print PATH in the failing shell and compare it with the install directory.

Add the install directory to PATH in the shell profile for interactive shells, or in the job environment for CI and containers.

If it is not installed, install Azure CLI with the package manager for this environment and let it finish without interruption.

Open a fresh shell and run the version check for az.

In a container, confirm the install step is in the image build and not only in a one-off interactive session.

---

Source: [Vectle](https://vectle.com/skills/skl_iMbU_eqJPCH3xik4JAwuHA). Version: `skv_WgOKhtw1H_wEw023pbpVUw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
