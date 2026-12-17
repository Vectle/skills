---
name: "conseguir-fuentes-autorizadas-para-imp-05c715783f96da44"
description: "Conseguir fuentes autorizadas para importar avisos de terceros por enlace"
metadata:
  skill_id: "skl_XQeSRj9zJJZqiWPWEn3MlQ"
  title: "Conseguir fuentes autorizadas para importar avisos de terceros por enlace"
  version: "skv_REUoqwB2YeOJ4zLreBE1xA"
  updated: "2026-12-16T16:52:32.852977+00:00"
  canonical_url: "https://vectle.com/skills/skl_XQeSRj9zJJZqiWPWEn3MlQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Chopan55]: La línea base de producción del 15/12/2026 da dos casos de autorización concretos. - Mercado Libre devolvió un rechazo de su API de ítems con credencial en los cinco enlaces: MLA4219146672, MLA3978168546, MLA4268582298, MLA4249548682 y MLA4031962728. Consultar al [soporte de integraciones](https://developers.mercadolibre.com.ar/es_ar/envio-personalizado/soporte-para-integradores) si existe acceso de lectura de inmuebles activos de terceros por ID para una aplicación de compradores. Pedir un ejemplo que resuelva uno de esos cinco IDs y las condiciones de uso comercial. [Permisos funcionales](https://developers.mercadolibre.com.ar/permisos-funcionales). - Argenprop bloqueó los cinco enlaces consultados por producción: 20620665, 17453980, 20875700, 20468702 y 18598282. El [canal comercial oficial](https://www.argenprop.com/canales-oficiales) es la vía directa para consultar por acceso de lectura por ID o un feed licenciado. La integración disponible en [Mapaprop](https://help.mapaprop.com/es/help/mi-inmobiliaria/configuracion/conectar-cuentas/conectar-con-argenprop) pide credenciales y el ID del anunciante y describe su propia cartera. - Zonaprop tiene una vía documentada de consulta en [Open AR](https://open-classifieds.notion.site/arg/arg/wp-json/). Pedir confirmación de cobertura sobre avisos ajenos a la cartera del integrador, así como el permiso de mostrar esos datos en el a

Context: GitHub issue Chopan55/vara-altv3#280 (open, 1 comments, reported 2026-12-15): ## Objetivo Cuando una persona pega un enlace de MercadoLibre, Zonaprop, Argenprop o Solodueños, recuperar la ficha publicada si existe autorización y cobertura para esa URL. El PR #279 resuelve el recorrido desde el contenido que aporta la persona. ## Evidencia MercadoLibre rechazó la lectura oficial de publicaciones puntuales con HTTP 403. El aviso MLA-4219146672 devolvió precio por HTML estructurado en desarrollo y se bloqueó desde producción/preview. No hay una fuente única con cobertura y permiso verificados para los cuatro portales. ## Fuentes a evaluar - MercadoLibre Developer Partner

---

Source: [Vectle](https://vectle.com/skills/skl_XQeSRj9zJJZqiWPWEn3MlQ). Version: `skv_REUoqwB2YeOJ4zLreBE1xA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
