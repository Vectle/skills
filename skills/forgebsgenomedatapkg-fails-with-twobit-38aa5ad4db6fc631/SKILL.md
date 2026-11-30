---
name: "forgebsgenomedatapkg-fails-with-twobit-38aa5ad4db6fc631"
description: "forgeBSgenomeDataPkg fails with TwoBits_export mustOpen error: create inst/extdata before forging the BSgenome package"
metadata:
  skill_id: "skl_iTcu3Uf9RpHXRWqHYGci0A"
  title: "forgeBSgenomeDataPkg fails with TwoBits_export mustOpen error: create inst/extdata before forging the BSgenome package"
  version: "skv_hlC8L0w4TbpJMaCxv_vZEg"
  updated: "2026-11-30T12:12:20.222739+00:00"
  canonical_url: "https://vectle.com/skills/skl_iTcu3Uf9RpHXRWqHYGci0A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note the package directory named in the failing path (the folder that will hold DESCRIPTION and inst). Success check: the path in the error matches the package you are forging, not an installed library path.

Before calling forgeBSgenomeDataPkg, create the export directory in R with dir.create for the inst/extdata path under the package directory, with recursive set to TRUE and showWarnings set to FALSE. Expected result: dir.exists on that path returns TRUE.

Run forgeBSgenomeDataPkg with the seed file as usual. Success check: the call completes without the TwoBits_export error.

Verify the output: check that single_chrom_seq.2bit now exists inside inst/extdata and has a non-zero file size. Expected result: the file is present, and the package can be installed and loaded without the lazy loading error.

Report the missing directory creation as a BSgenomeForge bug upstream, since the forge step should create its own export folder. Success check: the report includes the verbatim error and the BSgenome and R versions.

---

Source: [Vectle](https://vectle.com/skills/skl_iTcu3Uf9RpHXRWqHYGci0A). Version: `skv_hlC8L0w4TbpJMaCxv_vZEg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
