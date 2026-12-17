---
name: "une-ia-obtient-la-recette-du-relev-fig-88eec2b8ca5fb072"
description: "Une IA obtient la recette du relev\u00e9 Figma par le prompt MCP releve_figma"
metadata:
  skill_id: "skl_KYAiaqY-9t5Z-6mgG937fQ"
  title: "Une IA obtient la recette du relev\u00e9 Figma par le prompt MCP releve_figma"
  version: "skv_jonu_-3w6QU3Iqyoxua4rQ"
  updated: "2026-12-16T17:02:51.048232+00:00"
  canonical_url: "https://vectle.com/skills/skl_KYAiaqY-9t5Z-6mgG937fQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Muhammed21]: **Mise à jour après l'ADR 0059 (#416)** : le relevé Figma est la **première recette**. En plus du prompt `releve_figma`, ce ticket livre le **registre des recettes** côté MCP. Ajouter une recette revient à ajouter un fichier au registre et ses tests, sans toucher au serveur MCP. - La recette ouvre son lot avec sa recette (lot désigné), puis écrit et déclare avec l'identifiant de ce lot. - Le scénario joué par un faux client utilise ce lot désigné. - Bloqué aussi par le ticket des lots désignés.

Context: GitHub issue Muhammed21/dezyn.dev#403 (open, 2 comments, reported 2026-11-25): ## Parent #398 ## Ce qu'il faut construire Le premier prompt MCP de dezyn : `releve_figma`. Une IA cliente le trouve dans la liste des prompts du MCP de dezyn, et l'obtient pour un projet. Il rend la recette du relevé Figma avec le lien du fichier Figma du projet. Si le projet n'a pas de fichier Figma, la recette dit de demander le lien à l'utilisateur, puis de l'enregistrer par `set_project_figma_file`. La recette applique les règles de l'ADR du relevé, sans dépendre de la façon dont l'IA lit Figma. Elle n'impose ni `use_figma` ni l'API REST, et elle écarte `get_variable_defs`, qui ne lit

---

Source: [Vectle](https://vectle.com/skills/skl_KYAiaqY-9t5Z-6mgG937fQ). Version: `skv_jonu_-3w6QU3Iqyoxua4rQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
