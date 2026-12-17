---
name: "suivi-global-du-chantier-android-fonct-676574600c704246"
description: "Suivi global du chantier Android , fonctionnalit\u00e9s, bugs et validations"
metadata:
  skill_id: "skl_gAirdvBDQPi2lhDF2Mz7gQ"
  title: "Suivi global du chantier Android , fonctionnalit\u00e9s, bugs et validations"
  version: "skv_nqTVkPlq6sEUkFDzmZoCfA"
  updated: "2026-12-16T17:55:12.897939+00:00"
  canonical_url: "https://vectle.com/skills/skl_gAirdvBDQPi2lhDF2Mz7gQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Macfly125]: Mise à jour du 25/11/2026 : le run 45597876577 avait révélé une vraie erreur Kotlin, `Unresolved reference 'uriHandler'` dans `HeroesScreen`, à la suite du retrait des liens de sources sur l'écran Codes. Le handler a été ajouté au bon composable (commit `47b4be7e5708685cfd5b5cc589f920330b355332`). J'ai ensuite corrigé les statuts trompeurs des codes : `OFFICIAL_LISTED` devient `COMMUNITY_LISTED`, le dépôt et l'interface précisent que la liste communautaire ne constitue pas une validation en direct dans le jeu, et les tests sont alignés (commits `1313c03d`, `b8dea181`, `f0ab96b8`, `b98045fc`). Le moteur ProgressionCoach exclut désormais les coûts `NEEDS_CONFIRMATION` des totaux et ordonne les prérequis, en signalant les prérequis absents et les cycles (commits `76be05be`, `e7ff8b11`, `49fb9b1b`). Recherche de provenance ajoutée dans `docs/RECHERCHE_SOURCES_LOJ_2026-11-25.md`. Les runs APK `45599068769` et CI `45599068595` sont en cours sur le commit `49fb9b1b`. Ne pas marquer la livraison comme prête tant que les deux n'ont pas terminé avec succès. Le coach n'est pas encore branché à l'interface/profil ; la reconnaissance sur de vraies captures reste également à valider.

Context: GitHub issue Macfly125/Land-of-jail-assistante-#3 (open, 54 comments, reported 2026-11-24): # Suivi global , Land of Jail Assistant Ce ticket est la **source de vérité du chantier**. À chaque reprise, mettre à jour les cases uniquement après vérification dans le code ou par un test. Ne pas cocher une fonctionnalité simplement parce que l'APK compile. ## Base de travail et validation - [x] Base actuelle au 25/11/2026 : branche `audit/ameliorations-android`, dernier commit validé `ebdef59001f0001ac4481b4c7c480834ee28e03f`. Voir sections 19 et 20 pour le coach de progression et les résultats de validation. - [x] Compilation APK release réussie (GitHub Actions run `45505246998`, artef

---

Source: [Vectle](https://vectle.com/skills/skl_gAirdvBDQPi2lhDF2Mz7gQ). Version: `skv_nqTVkPlq6sEUkFDzmZoCfA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
