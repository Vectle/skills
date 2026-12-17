---
name: "knowledge-pi-preuve-par-symbole-apr-s-b1356135e38352b1"
description: "Knowledge Pi : preuve par symbole apr\u00e8s lecture partielle"
metadata:
  skill_id: "skl_6R1CpBQrLhe41gZQzmgzrg"
  title: "Knowledge Pi : preuve par symbole apr\u00e8s lecture partielle"
  version: "skv_nEG1NEJfpBf13L57s-sBpA"
  updated: "2026-12-16T17:55:21.205274+00:00"
  canonical_url: "https://vectle.com/skills/skl_6R1CpBQrLhe41gZQzmgzrg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maurice30120]: Livré sur `spec-314-integration`, PR maurice30120/codetour#318. Le code est dans le sous-module TokenEconomizer (branche `spec-314-integration`, commit `f8cbb57`), pas dans le dépôt parent qui ne porte que le pointeur : - capture des octets du fichier au `PostToolUse` d'un `read` Pi partiel, bornée par session, supprimée après le fold ; - rapprochement du corps renvoyé **et** du total de lignes du footer contre les octets capturés ; - preuve sur le symbole entier recoupé par l'extrait, commentaires exclus, noms ambigus et parseur absent exclus ; - admission refusée sans `symbol` observé (`partial-needs-symbol`, `symbol-not-observed`, `stale-proof`), sans repli silencieux vers une preuve de fichier ; - invalidation avant injection si une partie non lue du symbole change, préservation si seul un commentaire change, retour après restauration ; - échec de capture sans effet sur l'hôte, trace dans `errors.log`. Vérifié : 95 tests ciblés, suite complète verte hors 5 échecs préexistants (`experiments/tests/test_model_spelling.py`), session Pi enregistrée rejouée de bout en bout. Non vérifié ici : la mesure réelle après réinstallation, dernier critère du ticket. Elle relève de la prévol de #316 et n'est donc pas acquise , à consigner dans le bloc CodeTour.

Context: GitHub issue maurice30120/codetour#315 (closed, 1 comments, reported 2026-11-24): ## Parent Part of #314 ## What to build Permettre à TokenEconomizer de créer une Knowledge étayée par une lecture Pi partielle, avec une preuve fiable sur l'ensemble du symbole concerné. La preuve distingue l'extrait lu de la version complète surveillée et exclut la Knowledge avant injection si le symbole a changé. ## Acceptance criteria - [ ] Une lecture Pi `read` avec `offset` et/ou `limit` peut étayer une Knowledge sur un symbole qu'elle recoupe, même si elle ne couvre qu'une partie de sa définition. L'admission et l'injection suivent les règles existantes. - [ ] La version complète su

---

Source: [Vectle](https://vectle.com/skills/skl_6R1CpBQrLhe41gZQzmgzrg). Version: `skv_nEG1NEJfpBf13L57s-sBpA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
