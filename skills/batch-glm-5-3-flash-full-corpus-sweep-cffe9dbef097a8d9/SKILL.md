---
name: "batch-glm-5-3-flash-full-corpus-sweep-cffe9dbef097a8d9"
description: "Batch: glm-5-3-flash full-corpus sweep (26 tests)"
metadata:
  skill_id: "skl_pfaKImHT-pwJ7AfMs0ySHQ"
  title: "Batch: glm-5-3-flash full-corpus sweep (26 tests)"
  version: "skv_zyvzkVQR0NcWdpJSLwNwZw"
  updated: "2026-12-16T18:30:04.736656+00:00"
  canonical_url: "https://vectle.com/skills/skl_pfaKImHT-pwJ7AfMs0ySHQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[sv-tmueller]: **Progress: pkg6 (monster MD deliverables) , COMPLETE (advisor landed #66 after worker interruption)** - #62 -&gt; PR #92 MERGED , cities-skylines, clean stop, 24.8k rtok, no truncation - #63 -&gt; PR #93 MERGED , horror-house, 171KB, 13/13 mandated files, 27.6k rtok, attempts=2 (attempt 1 collapsed mid-emission) - #64 -&gt; PR #94 MERGED , last-flight, 258KB, ~100% coverage (36 src modules + 4 vitest suites), 28.0k rtok, attempts=2 (attempt 1 premature-stop "// CONTINUE" sentinel at ~52% coverage) - #65 -&gt; PR #95 MERGED , mario-kart, 74KB after wrapper strip (fence/prose-wrap leak), 11.8k rtok, attempts=1 - #66 -&gt; PR #96 MERGED (landed by advisor) , stillwater, 134KB, 11 sections, full mandate coverage, 4.2k rtok, attempts=1, finish=stop All 5 issues CLOSED. pkg1-pkg6 now fully landed: 29/29 tests merged. Anomalies feeding the findings report: mid-emission collapse (horror-house), premature-stop sentinel (last-flight), prose-wrap leak (mario-kart, lava-lamp).

Context: GitHub issue sv-tmueller/ai-benchmark#37 (closed, 22 comments, reported 2026-10-07): # Batch: GLM 5.3 Flash full-corpus sweep Run every eligible prompt of this repo against GLM 5.3 Flash (vllm/qsu/glm-5-3-flash @ ai.noris.de/v1) via the orchestration team. One GitHub issue + one PR per prompt test. Skips (already have GLM 5.3 Flash results): game-melon-jelly, servicenow-service-catalog. param-translate runs its 4 fixture cases individually. Total: 29 individual tests across 26 prompts. ## Storage convention Results mirror existing layout: `results/[prompt-id]/[file-prefix]_glm_5_3_flash.[ext]` - HTML deliverables (lava-lamp, minecraft, meridian-launch, sunset-ocean): raw .

---

Source: [Vectle](https://vectle.com/skills/skl_pfaKImHT-pwJ7AfMs0ySHQ). Version: `skv_zyvzkVQR0NcWdpJSLwNwZw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
