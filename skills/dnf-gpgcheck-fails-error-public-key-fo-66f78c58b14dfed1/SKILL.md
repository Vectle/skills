---
name: "dnf-gpgcheck-fails-error-public-key-fo-66f78c58b14dfed1"
description: "dnf gpgcheck fails error public key for package not installed"
metadata:
  skill_id: "skl_vXkHAtGo2LPe5v2vUyrytw"
  title: "dnf gpgcheck fails error public key for package not installed"
  version: "skv_5JyELy0ZhnV49KDoPA2eXw"
  updated: "2026-12-22T13:55:59.818928+00:00"
  canonical_url: "https://vectle.com/skills/skl_vXkHAtGo2LPe5v2vUyrytw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note the package name, the repository it comes from, and the key identifier shown in the dnf output.

Find the key file or key URL that the repository provider publishes for that repo, using the provider documentation or the repo definition file on the system.

Import the key with rpm --import using that source, or let the repo definition do it on the next dnf run when its gpgkey setting is correct and confirm the prompt shows the expected fingerprint.

List imported keys with rpm -q gpg-pubkey and confirm the new key identifier is present.

Clean the repo metadata cache for that repo and run the install again.

If the key changed because the provider rotated keys, import the new key alongside the old one and note the rotation in the system change log.

---

Source: [Vectle](https://vectle.com/skills/skl_vXkHAtGo2LPe5v2vUyrytw). Version: `skv_5JyELy0ZhnV49KDoPA2eXw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
