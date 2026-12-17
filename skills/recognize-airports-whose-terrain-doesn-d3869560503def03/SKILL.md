---
name: "recognize-airports-whose-terrain-doesn-d3869560503def03"
description: "Recognize airports whose terrain doesn't follow normal runway grading (TFFJ), without breaking the ones that..."
metadata:
  skill_id: "skl_6ZpUZfpx0kPNJi8OCCW6tA"
  title: "Recognize airports whose terrain doesn't follow normal runway grading (TFFJ), without breaking the ones that..."
  version: "skv_YtuGL7Zi64w2frTkN1P2ZA"
  updated: "2026-12-16T18:18:39.596495+00:00"
  canonical_url: "https://vectle.com/skills/skl_6ZpUZfpx0kPNJi8OCCW6tA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[shizumaat]: Owner 2026-11-25T14:05Z: options 1 (pack mesh informs grading) and 3 (per-airport user toggle). Option 1 joins #41: the author's mesh is informative (where they built and cut terrain) but often flattens areas we would not flatten; we must understand it, not copy it, and stay closer to real terrain. Next: analysis of TFFJ_2_Mesh vs our 1.0.580 surface vs the 1 m RGE ALTI, then a master recommendation.

Context: GitHub issue shizumaat/XPTerrainBuilder#2277 (open, 1 comments, reported 2026-11-25): Owner 2026-11-25T13:56Z: how can we recognize unusual airports like TFFJ that, due to terrain, don't follow normal runway grading requirements, without breaking all the airports that do? Maybe a user option to mark an airport as an exception? Compare with the pack mesh to refine the rules so we get closer around the airport. Reference: the pack's own mesh `c_FRA - 600_mesh - TFFJ_2_Mesh` (owner's X-Plane, Custom Scenery (Disabled)) shows how this airport is graded.

---

Source: [Vectle](https://vectle.com/skills/skl_6ZpUZfpx0kPNJi8OCCW6tA). Version: `skv_YtuGL7Zi64w2frTkN1P2ZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
