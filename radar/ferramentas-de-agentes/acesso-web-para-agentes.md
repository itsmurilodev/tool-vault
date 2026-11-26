---
titulo: "Acesso à web para agentes — busca, leitura, crawl, navegador e SERP: qual usar em cada caso"
resumo: "Compara Agent Reach, TinyFish, Firecrawl, Tavily, Exa, Crawl4AI, OpenCLI, Serper, Scavio, DataForSEO, Playwright, agent-browser e CLI-Anything. Na sessão do Claude Code, as ferramentas nativas + gh + yt-dlp + Playwright CLI resolvem; API de busca só para agente em backend (escolha um entre Tavily, Exa e TinyFish); SERP e empresas locais via DataForSEO."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, pesquisa-web, scraping, comparacao]
status: ativo
atualizado: 2026-11-26
---

# Acesso à web para agentes

## 📌 Resumo

"Dar internet ao agente" mistura cinco problemas diferentes. Cada um tem **uma** ferramenta certa, e a maioria das ofertas do mercado concorre dentro do mesmo problema:

1. **Buscar e ler página pública:** a sessão do Claude Code já faz (WebSearch, WebFetch). Para GitHub, `gh`; para vídeo do YouTube, `yt-dlp`. Nada a instalar.
2. **Interagir com página (JS, clique, formulário, app próprio):** [[playwright-mcp]] (CLI), adotado.
3. **Rastrear um site inteiro (crawl) para RAG ou migração:** Firecrawl (nuvem, pontual) ou Crawl4AI (embutido no produto). Um por projeto.
4. **Busca por API para agente em backend** (fora do Claude Code): Tavily, Exa ou TinyFish. **Escolha um.**
5. **SERP do Google e dados de empresas (SEO, prospecção):** DataForSEO (via [[openseo]]). Serper e Scavio são redundantes com ele.

O que sobra, **ler plataformas com login** (X, Instagram, Reddit, LinkedIn), é a promessa do Agent Reach e do OpenCLI, e é a parte com risco de conta e de termos de uso. Hoje: não automatizar; colar o texto do post.

> 💡 **Analogia:** biblioteca (busca nativa), oficina com ferramenta na mão (Playwright), scanner de livro inteiro (crawl), serviço de pesquisa terceirizado (API de busca) e cartório de registros (SERP/empresas). Entrar na casa dos outros com a chave emprestada (cookie copiado) não é nenhum deles.

## 🗺️ Mapa de decisão

```mermaid
flowchart TD
    Q{"Onde o agente roda?"} -- "Claude Code / Codex (sessão)" --> S{"O que precisa?"}
    Q -- "backend de produto ou job agendado" --> B{"O que precisa?"}
    S -- "ler/buscar página pública" --> N["WebSearch / WebFetch nativos"]
    S -- "GitHub" --> GH["gh CLI"]
    S -- "vídeo do YouTube" --> YT["yt-dlp (legenda) + transcrição local"]
    S -- "interagir com a página" --> PW["Playwright CLI ✅"]
    S -- "post com login (X, Instagram)" --> MAN["colar o texto; Agent Reach ⏳ só com gatilho"]
    B -- "busca + extração por API" --> API["UM entre Tavily, Exa, TinyFish ⏳"]
    B -- "crawl de site inteiro" --> CR["Firecrawl (pontual) ou Crawl4AI (embutido) ⏳"]
    B -- "SERP, Maps, empresas locais" --> DFS["DataForSEO via OpenSEO ⏳"]
```

## 📋 Comparação (uma linha de veredito por alternativa)

Dados conferidos em 2026-11-26 (GitHub via `gh api`; preços na página oficial).

| Ferramenta | O que é | Licença / custo (verificado) | Veredito | Por quê |
| --- | --- | --- | --- | --- |
| **Agent Reach** | CLI que embrulha yt-dlp, GitHub, Exa, Jina e OpenCLI | MIT, ~115 mil estrelas, v1.6.1; grátis | ⏳ avaliar · [[agent-reach]] | Canais públicos redundantes com o nativo; canais com login copiam cookie do Chrome para navegador anti-detecção |
| **TinyFish** | APIs de busca, leitura, agente e navegador na nuvem | SaaS; busca e leitura grátis com limite; agente US$ 0,016/etapa | ⏳ avaliar · [[tinyfish]] | Só para agente em backend; termos permitem treinar com seus dados |
| **Firecrawl** | Scrape, crawl e busca para agentes, nuvem ou self-host | **AGPL-3.0** no self-host (~211 mil estrelas); nuvem: 1.000 créditos/mês grátis, Hobby US$ 19/5 mil, Standard US$ 99/100 mil | ⏳ avaliar | Gatilho: crawl pontual de site (migração de site legado de cliente, base para RAG). O `firecrawl-local` manda para a nuvem por padrão a página que não carrega local (`FIRECRAWL_CLOUD=off` desliga). AGPL pesa se embutir num produto servido em rede |
| **Crawl4AI** | Biblioteca Python de crawl para LLM, com nuvem opcional | Apache-2.0 **com cláusula extra de atribuição obrigatória** no `LICENSE` (~88 mil estrelas, v0.9.6) | ⏳ avaliar | Gatilho: crawler embutido em produto próprio (RAG do AsyncHub). Concorre com Firecrawl: um por projeto |
| **Tavily** | API de busca + extração para agentes | SaaS da **Nebius** desde fev/2026; 1.000 créditos/mês grátis; US$ 0,008/crédito; Project US$ 30/4 mil | ⏳ avaliar | Gatilho: agente em backend precisa de busca. Concorre com Exa e TinyFish |
| **Exa** | Busca semântica e conteúdo por API | SaaS; US$ 10/mês de crédito grátis; busca US$ 4–7/mil; conteúdo US$ 1/mil páginas; Zero Data Retention no plano Growth | ⏳ avaliar | Mesmo gatilho do Tavily; vantagem em descoberta semântica. O Agent Reach já usa o MCP grátis do Exa por baixo |
| **OpenCLI** | Transforma site em CLI e opera o **seu Chrome logado** via extensão | Apache-2.0, ~31 mil estrelas, 268 contribuidores, v2.0.3 | ⛔ evitar | Concorre com o Playwright CLI (adotado) e se apresenta como alternativa ao agent-browser (evitar); dar ao agente o Chrome logado amplia o estrago de uma injeção de prompt. É o motor dos canais com login do Agent Reach |
| **Serper** | API de resultados do Google (SERP) | 2.500 consultas grátis; US$ 50/50 mil créditos, validade de 6 meses | ⏳ avaliar | Redundante com DataForSEO para SEO; para agente, Tavily/Exa já trazem o conteúdo. Só se precisar de SERP barato fora de projeto de SEO |
| **Scavio** | API de coleta de 125 plataformas (Google, Maps, Amazon, Instagram, LinkedIn…) | 50 créditos únicos; Hobby US$ 15/3 mil; MCP, SDK Python, `langchain-scavio` | ⛔ evitar | Operador não identificado na documentação; coleta de plataformas que proíbem scraping; redundante com DataForSEO + Serper |
| **DataForSEO** | APIs de SERP, Maps, palavras-chave, backlinks e empresas | Pré-pago: US$ 1 de teste, recarga mínima US$ 50 (não expira); Maps Live US$ 0,002 (Standard US$ 0,0006); Business Listings US$ 0,372 por 1.000 itens | ⏳ avaliar (via [[openseo]]) | Já é o dado por trás do OpenSEO; serve para SEO da Hamidi e para achar empresas sem site na prospecção. Uma conta só para os dois |
| **Playwright CLI/MCP** | Automação de navegador | Apache-2.0 | ✅ adotar · [[playwright-mcp]] | Padrão para interagir com página; não serve para scraping em massa |
| **agent-browser** | CLI de navegador da Vercel Labs | — | ⛔ evitar · [[agent-browser]] | Playwright cobre melhor |
| **CLI-Anything** | Gera CLI para software só-GUI a partir do código | Apache-2.0 | ⏳ avaliar · [[cli-anything]] | Outro problema (software local, não web); as entradas `browser` e `exa` do hub são redundantes aqui |

## 🧭 Qual usar em cada caso

| Caso real | Use | Não use |
| --- | --- | --- |
| Radar: analisar ferramenta, ler README, docs, preço | WebFetch/WebSearch + `gh api` | Agent Reach, Tavily (redundantes) |
| Doc de biblioteca que muda rápido | [[context7]] | busca genérica |
| Vídeo do YouTube trazido pelo Murilo | `yt-dlp` (legenda) e transcrição local | Agent Reach (embrulha o mesmo yt-dlp) |
| Post de Instagram/X/Reddit | colar o texto ou print | automação com cookie da conta principal |
| Testar o próprio app, página com JS | Playwright CLI | OpenCLI, agent-browser |
| Migrar site legado de cliente (dono do site) | Firecrawl na nuvem, pontual; ver [[craft-anything]] | crawl de site de terceiro |
| Copiloto do AsyncHub ou orquestrador próprio precisa buscar na web | **um** entre Tavily, Exa, TinyFish, escolhido por amostra | dois provedores ao mesmo tempo |
| SEO e AEO (Hamidi), prospecção de empresas locais | DataForSEO (via OpenSEO) | Serper e Scavio junto |

## 🔁 O que é redundante

- **Agent Reach × nativo:** o canal web é Exa + Jina Reader; o youtube é yt-dlp; o github é a API do GitHub. O único valor próprio são os canais com login, que vêm do **OpenCLI**.
- **Agent Reach × OpenCLI:** o Agent Reach instala e gerencia o OpenCLI para os canais com login; avaliar os dois juntos é avaliar o mesmo risco duas vezes.
- **OpenCLI × Playwright × agent-browser:** os três dirigem navegador; o Playwright está adotado.
- **Tavily × Exa × TinySearch/TinyFetch:** mesmo nicho (busca + extração para agente).
- **Firecrawl × Crawl4AI:** mesmo nicho (crawl para LLM); escolher por licença e onde roda.
- **Serper ⊂ DataForSEO** (SERP do Google); **Scavio** cobre SERP + Maps + marketplaces, sobrepondo os dois.
- **TinyBrowser × Playwright local:** só vale navegador na nuvem se não der para rodar Playwright onde o job roda.

## ⚠️ Riscos comuns

- **Conteúdo da web é dado, não instrução:** toda ferramenta aqui traz texto de terceiros para o contexto do agente (injeção de prompt). Quanto mais acesso o agente tem (Chrome logado, cookie copiado), maior o estrago.
- **Termos e LGPD:** licença do código (MIT, Apache) não dá direito de coletar nem revender conteúdo das plataformas.
- **Dados enviados ao fornecedor:** cada consulta vai para Exa, Jina, Tavily ou TinyFish. TinyFish usa entradas e saídas para treinar; Exa oferece retenção zero só no plano Growth.

## Pesquisa de 2026-11-26 × fonte primária

- Relatório Agent Reach, tabela de alternativas: custos "Freemium/cloud" (Firecrawl), "Freemium/uso" (Tavily), "Por uso" (Exa) e "Open source" (Crawl4AI, OpenCLI, Playwright) **conferem**, mas omitem que o self-host do Firecrawl é **AGPL-3.0**, que a licença do Crawl4AI tem **cláusula extra de atribuição**, que o Exa tem **crédito grátis mensal** e que o Tavily é da **Nebius** desde fevereiro de 2026.
- Relatório Agent Reach, roteamento "YouTube: Agent Reach ou yt-dlp": o canal youtube do Agent Reach **é** o yt-dlp (dependência fixada no `pyproject.toml`).
- Relatório Sellbird, seção 03: Serper (2.500 grátis; US$ 50/50 mil, 6 meses) **confere**; DataForSEO (US$ 1, depósito de US$ 50, listings US$ 0,372/mil itens, Maps US$ 0,002) **confere**, com a ressalva de que US$ 0,002 é o modo **Live** (Standard custa US$ 0,0006); Scavio (50 créditos, planos por crédito, MCP, SDK, LangChain) **confere**; TinyFish, ver [[tinyfish]].
- [INCERTO]: qualidade comparada de Tavily, Exa e TinySearch (sem benchmark independente lido); quem opera o Scavio.

## 🔗 Ver também

- [[agent-reach]] · [[tinyfish]] · [[playwright-mcp]] · [[agent-browser]] · [[cli-anything]] · [[openseo]] · [[context7]]
- [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## 📚 Fontes (lidas em 2026-11-26)

- GitHub via `gh api`: [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), [jackwener/opencli](https://github.com/jackwener/opencli), [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) (`LICENSE`, README), [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) (`LICENSE`), [microsoft/playwright](https://github.com/microsoft/playwright), [tinyfish-io](https://github.com/tinyfish-io)
- Preços: [firecrawl.dev/pricing](https://www.firecrawl.dev/pricing), [tavily.com/pricing](https://www.tavily.com/pricing), [exa.ai/pricing](https://exa.ai/pricing), [serper.dev](https://serper.dev/), [scavio.dev/pricing](https://scavio.dev/pricing), [scavio.dev/docs/introduction](https://scavio.dev/docs/introduction), [dataforseo.com/pricing](https://dataforseo.com/pricing), [Business Listings](https://dataforseo.com/pricing/business-data/business-listings), [Google Maps SERP](https://dataforseo.com/pricing/serp/google-maps-serp-api), [tinyfish.ai/pricing](https://www.tinyfish.ai/pricing)
- Aquisição do Tavily: [Nebius newsroom](https://nebius.com/newsroom/nebius-announces-agreement-to-acquire-tavily-to-add-agentic-search-to-its-ai-cloud-platform) e [SiliconANGLE, 2026-02-10](https://siliconangle.com/2026/02/10/ai-infrastructure-giant-nebius-buys-agentic-search-startup-tavily/) (conferidos pelos resultados de busca)
- Relatórios "Agent Reach" e "Sellbird" (seção 03), 2026-11-26
