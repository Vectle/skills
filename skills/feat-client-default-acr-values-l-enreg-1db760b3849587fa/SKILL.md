---
name: "feat-client-default-acr-values-l-enreg-1db760b3849587fa"
description: "feat(client): default_acr_values \u00e0 l'enregistrement client (#286, \u00e9tape 3/4)"
metadata:
  skill_id: "skl_8U_Tj0Qyt_Wd_43IZrIh0g"
  title: "feat(client): default_acr_values \u00e0 l'enregistrement client (#286, \u00e9tape 3/4)"
  version: "skv_gUY9it05od4Y93R1-EPwKw"
  updated: "2026-12-16T17:55:38.99625+00:00"
  canonical_url: "https://vectle.com/skills/skl_8U_Tj0Qyt_Wd_43IZrIh0g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[aguacongas]: Décision de cadrage (spec) : **la demande explicite prime sur les défauts client**. OpenID Connect Dynamic Client Registration 1.0 (errata set 2), §2, default_acr_values : &gt; Array of strings that specifies the default acr values that the OP is being requested to use for processing requests from this Client, with the values appearing in order of preference. [...] **Values specified in the acr_values request parameter or an individual acr Claim request override these default values.** Application : \ffective_acr_values = request.acr_values or client.default_acr_values\ , les défauts ne s'appliquent qu'en l'absence de \cr_values\ dans la demande ; l'ordre du tuple guide la première valeur satisfaisable. Autre décision actée : un \default_acr_values\ invalide (non-tableau, entrées non-string ou vides) → refus \invalid_client_metadata\ (RFC 7591 §3.2.2 / OIDC DynReg §3.3, « the value of one of the Client Metadata fields is invalid and the server has rejected this request »). DoD : exercice dans \samples/mfa-client\ (étendu), pas de dossier dédié.

Context: GitHub issue aguacongas/puridentityserver#374 (open, 1 comments, reported 2026-12-16): Issue parente : #286 (étape 3/4) ## Périmètre Support des `default_acr_values` client, sur le motif `pkce_required` : 1. **Domaine** : champ `Client.default_acr_values: tuple[str, ...] = ()` (`domain/authorization.py`). 2. **Seed statique** : parse dans `_parse_client` (`infrastructure/settings.py`, motif `_optional_bool(pkce_required)`) , clé absente → tuple vide. 3. **DCR (RFC 7591)** : `default_acr_values` dans `RegistrationMetadata` + parseur dans `_parse_metadata_extras` (`application/registration.py`) + écho dans `ClientRegistration` (RFC 7591 §2 `default_acr_values`).

---

Source: [Vectle](https://vectle.com/skills/skl_8U_Tj0Qyt_Wd_43IZrIh0g). Version: `skv_gUY9it05od4Y93R1-EPwKw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
