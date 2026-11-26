---
titulo: "TinyFish — APIs de busca, leitura de página e navegador na nuvem para agentes (SaaS)"
resumo: "SaaS fechado da Tiny Fish, Inc. (Palo Alto, US$ 47 mi de Série A em 2025, dona também do AgentQL): TinySearch e TinyFetch grátis com limite de taxa, agente web e navegador remoto pagos por uso. Os termos permitem usar suas entradas e saídas para treinar modelos. Avaliar: só serve a agente rodando em backend, não à sessão do Claude Code."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, pesquisa-web, saas, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: um agente rodando em backend (copiloto do AsyncHub, orquestrador próprio, pipeline de prospecção) precisa de busca e leitura de página por API, sem as ferramentas nativas do Claude Code; aí comparar TinySearch/TinyFetch (grátis) com Tavily e Exa numa amostra e ficar com um. TinyAgent/TinyBrowser só se precisar de navegador na nuvem que o Playwright local não atende."
quando_nao_usar: "Sessão de Claude Code ou Codex (WebSearch/WebFetch nativos e Playwright CLI já cobrem); dado de cliente ou dado pessoal nas consultas sem acordo próprio, porque os termos padrão permitem treinar modelos com entradas e saídas; como segundo provedor de busca ao lado de Tavily ou Exa; coleta em sites que proíbem automação, com o modo 'stealth'."
pre_requisito: "Um agente em backend com necessidade real de busca/leitura por API; leitura dos termos e da política de privacidade para o tipo de dado envolvido; teto de gasto na carteira (depósito mínimo US$ 10)."
---

# TinyFish

> **Radar: ⏳ avaliar.** É um pacote de APIs web para agentes, com busca e leitura de página de graça (com limite de taxa). Faz sentido só para agente rodando fora do Claude Code, e concorre de frente com Tavily e Exa. Atenção aos termos: suas entradas e saídas podem treinar os modelos deles.

## O que é

Serviço **fechado** (SaaS) da **Tiny Fish, Inc.**, corporação de Delaware (termos de uso), sediada em Palo Alto. Fundada em 2024, anunciou **US$ 47 milhões de Série A** em agosto de 2025, liderada pela ICONIQ (BusinessWire e SiliconANGLE, 2025-08-20); CEO Sudheesh Nair. A organização `tinyfish-io` no GitHub também mantém o **AgentQL** (MIT, ~1,5 mil estrelas), o servidor MCP (`tinyfish-mcp-server`, MIT, 18 estrelas), um cookbook e um fork de `playwright-stealth`. O serviço em si não é open source nem auto-hospedável (a documentação não fala nisso).

Produtos, todos com a mesma chave de API (preços lidos em tinyfish.ai/pricing em 2026-11-26):

| Produto | O que faz | Preço | Limite |
| --- | --- | --- | --- |
| TinySearch | busca web estruturada | **grátis** | 30 req/min, 500 req/h |
| TinyFetch | URL → conteúdo limpo | **grátis** | 150 URLs/min, 1.000 URLs/dia |
| TinyAgent | automação web em várias etapas, por objetivo em linguagem natural | US$ 0,016 por etapa | 2 execuções simultâneas |
| TinyBrowser | sessão de navegador remoto (Playwright/CDP) | US$ 0,002 por minuto | 5 sessões simultâneas |
| TinyMonitor | alerta quando uma página muda | US$ 0,005 por checagem (falha não cobra) | — |
| TinyResearch | relatório com fontes | US$ 2 por execução (US$ 3 no modo Max) | — |
| TinySets | dataset montado a partir da web | US$ 0,10 por linha | — |

- **Pay as you go:** sem assinatura; carteira com depósito mínimo de US$ 10; conta nova começa com **US$ 8** de saldo. Com saldo zero, TinySearch e TinyFetch continuam funcionando. Enterprise sob contrato (SSO, logs de auditoria, implantação dedicada, SLA).
- **Integração:** REST (`agent.tinyfish.ai/v1/...`), MCP para Claude e outros assistentes, página de contexto "For Coding Agents"; a página de preço cita SDKs e CLI. Há um modelo próprio, "Mako", para fluxos ao vivo.
- **Perfis de navegador "lite" ou "stealth"** e proxy por país (docs.tinyfish.ai).

## Quando usar

- Quando existir um agente em **backend** que precise pesquisar e ler páginas por API. Hoje não há: os agentes do Murilo rodam no Claude Code/Codex, que já têm busca e leitura nativas. O relatório Sellbird propõe usar o TinyFish para enriquecer leads de prospecção; isso só vira gatilho se o funil de prospecção sair do papel (ver o lote Sellbird).
- Navegador na **nuvem** (TinyBrowser) quando o Mac não puder rodar o Playwright, por exemplo um job agendado numa VPS sem Chrome. Mesmo assim, Playwright headless na própria VPS é a primeira opção.

## Quando não usar

- Em sessão do Claude Code: redundante com WebSearch/WebFetch e com o Playwright CLI ([[playwright-mcp]], adotado).
- Junto com Tavily ou Exa: os três vendem a mesma coisa (busca + extração para agente). Escolher um por projeto ([[acesso-web-para-agentes]]).
- Com dado de cliente: os termos dão à TinyFish licença para usar prompts, entradas, saídas e execuções para "train, fine-tune, evaluate, and improve" seus modelos, com salvaguarda só contra revelar informação confidencial a outros clientes. Sem acordo Enterprise que mude isso, não mandar dado pessoal (LGPD).
- Para driblar bloqueio de site com o perfil "stealth": os termos jogam no cliente a responsabilidade de cumprir a lei e mandam revisar os termos dos sites de terceiros.

## Como usar (se o gatilho aparecer)

1. Criar a conta (o usuário cria; o agente não cria conta).
2. Rodar a mesma amostra de 20–30 consultas reais em TinySearch/TinyFetch, Tavily e Exa; comparar relevância, conteúdo extraído, latência e custo por resposta certa.
3. Ficar com um provedor, atrás de um adaptador fino no backend, com timeout e teto de gasto.

## Riscos e custos

- **Dependência de fornecedor** jovem (fundada em 2024) e com preço de busca/leitura em US$ 0, que pode mudar. O limite gratuito (500 buscas/h, 1.000 URLs/dia) basta para protótipo, não para volume.
- **Uso dos dados para treino** pelos termos padrão; retenção: a política de privacidade não foi lida [INCERTO].
- **Saldo promocional** expira em 12 meses e não é reembolsável (termos).
- Qualidade da busca e do TinyAgent: sem benchmark independente encontrado [INCERTO].

## Pesquisa de 2026-11-26 × fonte primária

Afirmações do relatório Sellbird (seção 03):

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| "Infraestrutura web para agentes: pesquisa, extração, navegação e tarefas web" | ✅ (TinySearch, TinyFetch, TinyBrowser, TinyAgent, além de Monitor, Research e Sets) | tinyfish.ai/pricing, docs.tinyfish.ai |
| "Modalidade gratuita e recursos por consumo; valores exatos não consolidados" | ✅ e agora consolidados: busca e leitura grátis com limite; agente US$ 0,016/etapa; navegador US$ 0,002/min; US$ 8 iniciais; depósito mínimo US$ 10 | tinyfish.ai/pricing |
| Usar para "criar adaptador que selecione busca simples, fetch ou navegação" | ✅ razoável, mas é arquitetura proposta, não recurso do produto | — |
| Prioridade "Alta" | ❌ não há agente em backend que precise disso hoje; ver o veredito | contexto do vault |
| Não mencionado | termos permitem treinar modelos com seus dados; perfil "stealth"; mesma empresa do AgentQL | tinyfish.ai/terms, GitHub `tinyfish-io` |

## Ver também

- [[acesso-web-para-agentes]] · [[agent-reach]] · [[playwright-mcp]]
- [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [tinyfish.ai/pricing](https://www.tinyfish.ai/pricing): produtos, preços e limites (lido em 2026-11-26)
- [docs.tinyfish.ai](https://docs.tinyfish.ai/): superfícies de API, MCP, perfis lite/stealth (2026-11-26)
- [tinyfish.ai/terms](https://www.tinyfish.ai/terms): entidade contratante, uso de dados para treino, saldo promocional (2026-11-26)
- [github.com/tinyfish-io](https://github.com/tinyfish-io): repositórios AgentQL, tinyfish-mcp-server, cookbook (2026-11-26)
- [BusinessWire, 2025-08-20](https://www.businesswire.com/news/home/20250820555825/en): Série A de US$ 47 milhões; [SiliconANGLE](https://siliconangle.com/2025/08/20/tinyfish-raises-47m-expand-deployment-enterprise-web-agents/) (conferidos só pelos resultados de busca, sem abrir as páginas, em 2026-11-26)
- Relatório "Sellbird e o ecossistema de prospecção com IA", seção 03, 2026-11-26
