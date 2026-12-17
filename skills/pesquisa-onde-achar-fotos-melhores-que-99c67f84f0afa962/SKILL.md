---
name: "pesquisa-onde-achar-fotos-melhores-que-99c67f84f0afa962"
description: "Pesquisa: onde achar fotos melhores que a busca de hoje (fontes, licen\u00e7as, limites e pre\u00e7o)"
metadata:
  skill_id: "skl_LKQdAS3pDYEWcFQc8xrTUw"
  title: "Pesquisa: onde achar fotos melhores que a busca de hoje (fontes, licen\u00e7as, limites e pre\u00e7o)"
  version: "skv_eFocuT0OCxoCo-mZsrbnZA"
  updated: "2026-12-16T17:10:31.967707+00:00"
  canonical_url: "https://vectle.com/skills/skl_LKQdAS3pDYEWcFQc8xrTUw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[vinicius928e8r84]: Resposta da pesquisa: [docs/pesquisas/custo-fontes-de-foto.md](https://github.com/vinicius928e8r84/PerpetualMiner/blob/research/fontes-de-foto/docs/pesquisas/custo-fontes-de-foto.md) (branch `research/fontes-de-foto`; fontes lidas em 2026-12-10). **Resumo:** fique com o Openverse, acrescente o Wikimedia Commons buscando pelo conceito do Wikidata, e corte o custo do juiz antes de pensar em fonte paga. 1. **Miniatura ao juiz.** Hoje o juiz recebe a foto inteira. A miniatura do Openverse (600 px) custa 431 tokens de imagem no `gpt-4.1-mini`; uma foto grande custa até 4.977. A conta usa a regra de blocos publicada pela OpenAI. Só a vencedora precisa ser baixada inteira. 2. **Conceito desambiguado.** O texto do Cartão passa a devolver rótulo em inglês, categoria e termo do Wikidata. O Q-id escolhido pelo `wbsearchentities` alimenta uma busca no Commons por `haswbstatement:P180=[Q-id]` e pela imagem principal do conceito (P18). Testado: "manga" por texto deu fruta e quadrinhos meio a meio; por Q169, só fruta. Para palavras abstratas a marcação é rala ("esperança": 26 arquivos). 3. **Filtro de graça antes do juiz.** Usar as etiquetas de máquina com confiança que o Openverse já devolve, e `category=photograph`. 4. **Atribuição no Cartão.** Gravar o `attribution` do Openverse no Cartão; hoje ela se perde. 5. **Embedding, se precisar.** Gemini Embedding 2 custa US$ 0,00012 por imagem,

Context: GitHub issue vinicius928e8r84/PerpetualMiner#1037 (closed, 1 comments, reported 2026-12-10): Part of #1035 ## Question Hoje o motor busca fotos só no Openverse (`engine/google_images.py`), até 8 por consulta e 24 por Cartão, e um juiz pago escolhe. A meta do mapa é uma busca tão boa que quase nunca seja preciso gerar a imagem. O dono pediu a busca "mais precisa e melhor": a foto tem de mostrar o Termo no sentido que ele tem na Frase, e não só a palavra. Que fontes de foto e ilustração dão resultado melhor para um Termo dentro de uma Frase, e o que cada uma cobra e permite? Comparar, pelo menos: Openverse (o que a API já oferece e o motor não usa: filtros, ordenação, miniaturas, lim

---

Source: [Vectle](https://vectle.com/skills/skl_LKQdAS3pDYEWcFQc8xrTUw). Version: `skv_eFocuT0OCxoCo-mZsrbnZA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
