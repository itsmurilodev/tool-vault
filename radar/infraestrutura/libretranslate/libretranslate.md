---
titulo: "LibreTranslate — API de tradução self-hosted e offline (Argos Translate)"
resumo: "API REST de tradução e detecção de idioma, AGPL-3.0, que roda offline com modelos Argos (51 idiomas na instância oficial, com pt e pt-BR). A API pública exige chave paga (a partir de US$ 29/mês). Nenhum produto da Async traduz em volume hoje: avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/infraestrutura, open-source, traducao, api, self-hosted]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: infraestrutura
natureza: ferramenta
quando_usar: "Gatilho: um produto da Async (ou de cliente) precisar traduzir texto simples em volume (descrições, tickets, mensagens) com exigência de privacidade ou operação offline, e o custo do LLM já usado nesse volume ficar medido como alto. Teste em Docker local com os pares de idioma reais."
quando_nao_usar: "Marketing, contrato, texto jurídico ou técnico sem revisão; tradução eventual que o LLM já faz de graça no fluxo; produção sem limite de recurso (os modelos ocupam memória e CPU); modificar e oferecer como serviço sem publicar o código (AGPL)."
pre_requisito: "Volume de tradução medido num produto; amostra real dos textos para comparar com o LLM; servidor com memória para os modelos dos pares usados."
---

# LibreTranslate

> **Radar: ⏳ avaliar.** Útil quando privacidade, offline e volume se juntam. Nenhum produto da Async tem essa combinação hoje: o site institucional e os apps são em português e a tradução eventual sai do LLM que já está no fluxo.

## O que é

`LibreTranslate/LibreTranslate` (site libretranslate.com). API de tradução de texto e detecção de idioma, sem depender de Google ou Azure: o motor é a biblioteca `argosopentech/argos-translate` (MIT, ~6,7 mil estrelas). Dados da API do GitHub em 2026-11-26:

- Licença **AGPL-3.0**; criado em 2020-12-19; ~17,9 mil estrelas, ~1,9 mil forks; ~312 contribuidores (contagem da API, com anônimos); release `v1.10.0` em 2026-11-24. Há diretrizes de marca (`TRADEMARK.md`).
- Instância oficial (`/languages`, consultada em 2026-11-26): **51 idiomas**, incluindo `pt` e `pt-BR`.
- **API pública exige chave:** uma chamada sem chave a `libretranslate.com/translate` respondeu "Visit https://portal.libretranslate.com to get an API key" (2026-11-26).
- Planos hospedados (portal.libretranslate.com, lido em 2026-11-26): **Pro** US$ 29/mês (picos de 80 traduções/min, ~20/min sustentado) e **Business** US$ 58/mês (picos de 200/min, ~50/min sustentado); limite de **2.000 caracteres por chamada**; sem chave grátis para baixo volume.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| API de tradução e detecção de idioma, baseada em Argos Translate | Confere |
| Processamento offline com modelos locais | Confere (README: "entirely self-hosted") |
| REST/OpenAPI, CLI, Docker, self-hosting | REST e Docker conferem pela documentação ligada no README; CLI e OpenAPI não conferi [INCERTO] |
| AGPL-3.0; serviço público pode exigir chave | Confere; a pública **exige** chave paga |
| "Qualidade varia conforme par de idiomas" | Plausível; não testei [INCERTO] |

## Quando usar

- Produto que traduz mensagens de usuários (ex.: atendimento multilíngue no [[app-asynchub]]) com volume alto e dado que não pode sair do servidor.

## Quando não usar

- Para texto que vai ao público sem revisão.
- Quando o LLM do fluxo já traduz o pouco que aparece: mais um serviço para manter, sem ganho.

## Como usar (se o gatilho aparecer)

1. Subir em Docker local só com os pares de idioma necessários.
2. Comparar 50 textos reais com o LLM atual (qualidade e custo por mil textos) e registrar o resultado.
3. Em produção, limitar CPU/memória e fixar a versão dos modelos.

## Riscos e custos

- **Infra:** CPU, memória e disco para os modelos; o "grátis" é só a licença.
- **AGPL:** modificar e oferecer a terceiros obriga a publicar o código; integrar por API sem modificar é o caso comum.
- **Qualidade** inferior a LLM em texto com contexto; tradução híbrida (simples no LibreTranslate, difícil no LLM) é a arquitetura sugerida pelo relatório, ainda hipótese.

## Ver também

- [[app-asynchub]] · [[categoria-infraestrutura]] · [[catalogo-do-radar]]

## Fontes

- [github.com/LibreTranslate/LibreTranslate](https://github.com/LibreTranslate/LibreTranslate): README, LICENSE, API do GitHub, lidos em 2026-11-26
- [libretranslate.com/languages](https://libretranslate.com/languages) e chamada sem chave a `/translate`, em 2026-11-26
- [portal.libretranslate.com](https://portal.libretranslate.com), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção LibreTranslate
