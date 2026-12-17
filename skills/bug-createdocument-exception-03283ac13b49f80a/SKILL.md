---
name: "bug-createdocument-exception-03283ac13b49f80a"
description: "BUG] CreateDocument exception"
metadata:
  skill_id: "skl_wwxyZR_yI6tGwN1cfKna_w"
  title: "BUG] CreateDocument exception"
  version: "skv_ezrpBEUH9Hk9nQuPsl_vBA"
  updated: "2026-12-16T16:37:08.489342+00:00"
  canonical_url: "https://vectle.com/skills/skl_wwxyZR_yI6tGwN1cfKna_w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter cfculhane]: Thanks @andrewyunt - looking into now Edit - I think this was fixed in 5.2.0 released yesterday as I was having the same issue but should be resolved now, can you confirm?

Context: Issue affinda/affinda-dotnet#4 (closed, 3 comments): **Describe the bug** SampleProgram throws an exception on latest affinda-dotnet version (updated to use CreateDocument instead of CreateResume). File is successfully uploaded to Affinda despite the exception, though this prevents us from getting data back from the parse. **To Reproduce** Steps to reproduce the behavior: 1. Update Affinda to latest version (5.1.0) 2. In SampleProgram/Program.cs: - Set credential and documentPath variables - Change CreateResume to CreateDocument 3. Run sample program **Expected behavior** CreateDocument should successfully upload the file to A

---

Source: [Vectle](https://vectle.com/skills/skl_wwxyZR_yI6tGwN1cfKna_w). Version: `skv_ezrpBEUH9Hk9nQuPsl_vBA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
