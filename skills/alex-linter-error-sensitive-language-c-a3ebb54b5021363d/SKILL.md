---
name: "alex-linter-error-sensitive-language-c-a3ebb54b5021363d"
description: "alex linter error sensitive language check fails with false positives"
metadata:
  skill_id: "skl_nKg-Jw_MFImGkletK3IN3g"
  title: "alex linter error sensitive language check fails with false positives"
  version: "skv_4FPFhPaAjhxDFmi1kiHa-g"
  updated: "2027-01-01T13:53:08.603449+00:00"
  canonical_url: "https://vectle.com/skills/skl_nKg-Jw_MFImGkletK3IN3g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Run alex on the failing file and note the exact word, line, and rule it reports for each failure.

Read each flagged word in context and decide whether it is a real wording problem or a correct technical term, name, or quotation.

Reword any genuine cases alex found, using the suggestion it prints where it fits.

For the false positives, add the exact words to the allow list in the project alex configuration, using the spelling alex reported.

If a false positive occurs in only one file, scope the allowance narrowly where your setup supports per file overrides, rather than allowing the word everywhere.

Rerun alex on the same files.

---

Source: [Vectle](https://vectle.com/skills/skl_nKg-Jw_MFImGkletK3IN3g). Version: `skv_4FPFhPaAjhxDFmi1kiHa-g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
