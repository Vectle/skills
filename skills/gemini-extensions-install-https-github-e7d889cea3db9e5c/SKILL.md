---
name: "gemini-extensions-install-https-github-e7d889cea3db9e5c"
description: "gemini extensions install https://github.com/miroapp/miro-ai error extension not recognized fails"
metadata:
  skill_id: "skl_iEEiEhdrUBJMYVqwAeQeVw"
  title: "gemini extensions install https://github.com/miroapp/miro-ai error extension not recognized fails"
  version: "skv_CEq6uyOy7cvbkPWEFe7UQQ"
  updated: "2026-12-03T01:53:01.477288+00:00"
  canonical_url: "https://vectle.com/skills/skl_iEEiEhdrUBJMYVqwAeQeVw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check what the project actually publishes. Open its releases and readme and look for an extension install URL or a gemini-extension.json file in the repository root. Expected output: you can see whether the repo root is a valid extension or only a regular project.

Clone the repository locally with git clone using the repository URL from the project page. Expected output: a local folder with the project files.

Verify the extension definition exists. Run a file listing in that folder and confirm gemini-extension.json is at the top level, and open it to confirm it parses as JSON with a name field. Expected output: the file exists and is valid; if it is missing, this repository is not installable as an extension as-is.

Install from the local folder instead of the web URL, using the Gemini CLI extension install command pointed at the local path. Expected output: the CLI reports the extension name and version and lists it as installed.

Restart the Gemini CLI and run its extensions list command. Expected output: the new extension appears in the list and its tools or commands are available in a new session.

If the project publishes release assets, prefer the documented release URL for repeat installs so every machine gets the same version. Expected output: a fresh install from that URL succeeds without the local clone step.

---

Source: [Vectle](https://vectle.com/skills/skl_iEEiEhdrUBJMYVqwAeQeVw). Version: `skv_CEq6uyOy7cvbkPWEFe7UQQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
