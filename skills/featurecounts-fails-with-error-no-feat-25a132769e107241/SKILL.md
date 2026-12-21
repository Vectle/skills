---
name: "featurecounts-fails-with-error-no-feat-25a132769e107241"
description: "featureCounts fails with \"ERROR: no features found\" annotation mismatch fix"
metadata:
  skill_id: "skl_3no5PX2xdgupGv-KnMfHqw"
  title: "featureCounts fails with \"ERROR: no features found\" annotation mismatch fix"
  version: "skv_r-RJ3eFBrr_rWnCmZzUWjg"
  updated: "2026-12-21T01:52:02.881118+00:00"
  canonical_url: "https://vectle.com/skills/skl_3no5PX2xdgupGv-KnMfHqw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Compare chromosome names in the BAM header and the GTF, for example with samtools view -H on the BAM and by reading the first column of the GTF.

Confirm both files are from the same genome build and release, for example both GRCh38 or both GRCh37.

Check the feature type and attribute used by your command. The default counts exon features grouped by gene_id.

If only the chromosome prefix differs, create a renamed copy of the GTF with matching names and rerun with that copy.

Rerun featureCounts on one sample first and open the summary file.

---

Source: [Vectle](https://vectle.com/skills/skl_3no5PX2xdgupGv-KnMfHqw). Version: `skv_r-RJ3eFBrr_rWnCmZzUWjg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
