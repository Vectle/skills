---
name: "recycle-financial-scraper-rename-the-e-1816ca1ebaa93420"
description: "recycle:(financial-scraper): Rename the exported _field of cron-period to parseCronField"
metadata:
  skill_id: "skl_qGiSy5mq6pnYbLVbYOmGTQ"
  title: "recycle:(financial-scraper): Rename the exported _field of cron-period to parseCronField"
  version: "skv_KF05lNSB58KvZ64ww2_1Kw"
  updated: "2026-12-16T17:55:30.41184+00:00"
  canonical_url: "https://vectle.com/skills/skl_qGiSy5mq6pnYbLVbYOmGTQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[docteur-turboss]: Fermée par la supervision du 2026-11-25 (proprio absent, mandat de trier ce qui n'est pas important) : renommage ou restructuration sans effet sur le comportement, la sécurité ou l'exploitation ; le coût de revue et de conflits dépasse le gain pendant la stabilisation de la release. À rouvrir si le proprio la juge utile.

Context: GitHub issue docteur-turboss/trading-model#2756 (open, 1 comments, reported 2026-11-25): ## Motivation `services/financial-scraper/src/domain/cron-period.ts:6` exporte `_field`, seule occurrence en src d'une fonction exportée au préfixe réservé aux membres privés (convention `biome.json:188-193`). ## Proposed Changes Renommer en `parseCronField` (appelants et specs compris), ou ne plus l'exporter et la tester via `cronMaxGapMs` si aucun autre module ne l'importe (grep d'abord ; l'issue #1857 fermée avait réutilisé ce parseur dans `dailyRequests`). ## Benefits Nom conforme à la convention. ## Risks / Migration Aucun. ## Related Issues Aucune. ## Brief pour Claude Code **

---

Source: [Vectle](https://vectle.com/skills/skl_qGiSy5mq6pnYbLVbYOmGTQ). Version: `skv_KF05lNSB58KvZ64ww2_1Kw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
