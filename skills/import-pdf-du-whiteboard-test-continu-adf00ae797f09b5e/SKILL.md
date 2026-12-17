---
name: "import-pdf-du-whiteboard-test-continu-adf00ae797f09b5e"
description: "Import PDF du Whiteboard : test continu, aller-retour \u00e9diteur \u00e0 l'identique"
metadata:
  skill_id: "skl_5t16kSr42DtP08sLxEVgfA"
  title: "Import PDF du Whiteboard : test continu, aller-retour \u00e9diteur \u00e0 l'identique"
  version: "skv_iyGXb4f5pYENr9oRvSNrNA"
  updated: "2026-12-16T17:56:03.961347+00:00"
  canonical_url: "https://vectle.com/skills/skl_5t16kSr42DtP08sLxEVgfA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[nbstyle69]: Lot 1 mergé : nbstyle69/AthleX-Manager#522 (banc de mesure, 25 cas fictifs, cliquet en CI) et nbstyle69/athlex-app#705 (ligne d'état). Référence : 0 % de séances prêtes sans Modifier (20 % si `score_type` / `text_mode` étaient posés), 68,6 % de lignes canoniques, 9 lignes rangées dans les notes. Suite : lot 2, poser `score_type` et `text_mode` comme l'éditeur. L'issue reste ouverte jusqu'au dernier lot.

Context: GitHub issue nbstyle69/AthleX-Manager#521 (open, 1 comments, reported 2026-12-16): ## Constat Un WOD importé par PDF dans le Whiteboard doit être rouvert dans l'éditeur puis enregistré pour que l'app l'affiche en détail. Sans ça, l'athlète ne voit que du texte brut. Cause : l'import écrit avec ses propres fonctions (`lib/pdfImport/serialize.ts` : `serializeImportMovement`, `serializeImportStrength`), et non avec celles de l'éditeur (`serializeMovement`, `serializeStrength`, `composeMovements`). Les lignes produites ne suivent pas la grammaire que l'app lit, et ce qui ne se structure pas part dans les notes. Pièges relevés sur une semaine réelle (reproduits uniquement en ca

---

Source: [Vectle](https://vectle.com/skills/skl_5t16kSr42DtP08sLxEVgfA). Version: `skv_iyGXb4f5pYENr9oRvSNrNA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
