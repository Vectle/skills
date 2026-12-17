---
name: "cadena-de-opciones-estimada-desde-las-ed637e84bef8ac0c"
description: "Cadena de opciones estimada desde las velas de la acci\u00f3n (simulada o real)"
metadata:
  skill_id: "skl_gLFKs2TWfwHFcRrn2x2jTg"
  title: "Cadena de opciones estimada desde las velas de la acci\u00f3n (simulada o real)"
  version: "skv__QBN2u8grkVX24sDj4dtdA"
  updated: "2026-12-16T17:38:27.403875+00:00"
  canonical_url: "https://vectle.com/skills/skl_gLFKs2TWfwHFcRrn2x2jTg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[javiermolinaalonso]: ## Revisión , ronda 2 **Veredicto:** APPROVED ### Trazabilidad criterio → test → código | Criterio | Test | Código | OK | |----------|------|--------|----| | CA-1 | `OptionChainServiceTest.same_candles_same_valuation_whatever_the_model_and_seed`; `OptionChainsTest.same_candles_same_valuation_whatever_the_asset`; `OptionVolatilitySourceTest` | `ImpliedVolatilitySurfaces`, `OptionChains`, `OptionChainService` | sí (sin cambios desde la ronda 1) | | CA-2 | `OptionChainControllerTest.imported_ticker_returns_the_same_format`; `OptionChainServiceTest.imported_ticker_with_enough_history_has_a_chain` | `OptionChainService.report` | sí | | CA-3 | `CandleVolatilityTest`, `ImpliedVolatilitySurfacesTest` y `OptionChainsTest` `.ignores_candles_after_the_session` | `CandleVolatility.at` | sí | | CA-4 | `OptionChainServiceTest.rejects_a_session_without_252_previous_sessions`, `rejects_a_short_imported_ticker`; `OptionChainControllerTest.short_history_is_400_session`; web `chain.test.ts` | `OptionChainService.requireHistory`; `OptionChainController` (descripción del 400 desde `CandleVolatility.HISTORY_SESSIONS`, #265); `chain.ts`, `options-page.ts` | sí | | CA-5 | `ImpliedVolatilitySurfacesTest.recovers_a_constant_volatility_of_thirty_percent`, `recovers_on_average_a_gbm_of_thirty_percent` | `CandleVolatility` + `EquitySurfaceProfile` | sí | | CA-6 | `ImpliedVolatilitySurfacesTest.recent_turb

Context: GitHub issue javiermolinaalonso/stocksimulator#257 (closed, 4 comments, reported 2026-12-15): ## Problema Hoy la IV de la cadena de opciones sale de la volatilidad del modelo que generó la acción (#221), así que los tickers reales importados no tienen cadena (la API responde 400). El motor de opciones debe analizar las velas de la acción pedida, sea simulada o real, estimar su volatilidad y valorar la cadena con ella, sin depender del modelo ni de la semilla de generación. ## Historias de usuario - Como analista quiero ver la cadena de opciones de cualquier acción, también de un ticker real importado, con una IV estimada a partir de su propio histórico, para estudiar cómo se valoraría

---

Source: [Vectle](https://vectle.com/skills/skl_gLFKs2TWfwHFcRrn2x2jTg). Version: `skv__QBN2u8grkVX24sDj4dtdA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
