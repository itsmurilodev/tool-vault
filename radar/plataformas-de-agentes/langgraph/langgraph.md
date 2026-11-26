---
titulo: "LangGraph (e LangChain) — orquestração de agentes com estado, checkpoint e aprovação humana"
resumo: "Framework MIT de baixo nível (Python e JS/TS) para agentes de longa duração como grafo, com execução durável, interrupção para aprovação e memória; o LangChain ao redor integra modelos e ferramentas, e LangSmith é o pago. Referência de padrão, não substituto do Orquestra (que já roda sobre o Claude Agent SDK). Avaliar para backend de cliente."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, framework]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Gatilho: um backend de produto ou de cliente precisa de um fluxo de agente que dura minutos ou dias, sobrevive a reinício (checkpoint), pausa para aprovação humana em passo sensível e roda no servidor com chave de API, e uma máquina de estados própria ficaria maior que o framework. LangGraph.js primeiro, por ser a stack TypeScript."
quando_nao_usar: "Para trocar o motor do Orquestra (já usa Claude Agent SDK e ACP); para chamada única de LLM ou automação determinística; ao lado de CrewAI no mesmo projeto; para agentes de código no seu dia a dia (Claude Code, Codex e os orquestradores do radar já cobrem)."
pre_requisito: "Fluxo de agente descrito (estados, transições, onde o humano aprova) e decisão registrada em ADR do projeto, comparando com máquina de estados própria."
---

# LangGraph (e LangChain)

> **Radar: ⏳ avaliar.** Vale estudar os padrões (grafo explícito, checkpoint, `interrupt` para aprovação), e é o framework que você escolheria se um backend precisar disso. Não é para migrar o Orquestra, que já tem motor próprio sobre o Claude Agent SDK.

## O que é

- **LangGraph** (`langchain-ai/langgraph`, Python, e `langchain-ai/langgraphjs`, TypeScript): framework de baixo nível para agentes com estado como grafo. Recursos que o README destaca: execução durável (retoma de onde parou após falha), human-in-the-loop (inspecionar e alterar estado em qualquer ponto), memória curta e longa. Pode ser usado sem o LangChain.
- **LangChain** (`langchain-ai/langchain`): integrações com modelos, ferramentas e bancos; hoje se apresenta como "plataforma de engenharia de agentes".
- **Deep Agents** (`langchain-ai/deepagents`, MIT, ~31,6 mil estrelas, desde 2025-07): camada pronta com planejamento e subagentes.
- **LangSmith:** tracing, avaliação e deploy, **pago** (o README do LangGraph aponta para ele em debug e produção).

Dados verificados via `gh api` em 2026-11-26:

| Repositório | Licença | Estrelas | Contribuidores | Última release |
| --- | --- | --- | --- | --- |
| langgraph (Python) | MIT | ~45,5 mil | ~295 | 1.2.24 (2026-11-20) |
| langgraphjs | MIT | ~3,4 mil | ~162 | `@langchain/langgraph-cli` 1.8.1 (2026-11-20) |
| langchain | MIT | ~150 mil | milhares (~3,7 mil páginas na contagem) | langchain-core 1.8.5 (2026-11-25) |

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| LangGraph MIT, roda local ou em VPS; LangSmith e modelos com custo próprio | Confere. |
| Grafos condicionais, checkpoints, human-in-the-loop, subagentes, MCP | Confere no README e docs (durable execution, interrupts, memory). |
| "LangGraph pode ser usado independentemente do LangChain" | Confere. |
| Deep Agents fornece planejamento e subagentes | Confere (repositório próprio, MIT). |
| "Comparar uma prova de conceito com o orquestrador existente" | **Ajuste:** o relatório não inspecionou o Orquestra. Ele é app local em Electron/TypeScript que roda Claude Code via `@anthropic-ai/claude-agent-sdk` e outros agentes via ACP, com assinatura (janelas de uso), não chave de API. LangGraph orquestra chamadas de modelo por API; o encaixe é ruim e a migração não resolve dor conhecida. |
| Ecossistema JS/TS | Confere, mas o langgraphjs tem ~13 vezes menos estrelas que o Python: a documentação e os exemplos são Python-first. |

## Quando usar

- Backend de cliente ou do AsyncHub com fluxo agêntico durável e aprovação humana (ex.: triagem de pedido que espera o gerente aprovar), quando escrever a máquina de estados à mão ficaria maior que o framework.
- Como **referência de desenho** para o Orquestra: estados explícitos, checkpoint, `interrupt` antes de ação sensível, limites por nó. Copiar a ideia, não a dependência.

## Quando não usar

- Trocar o motor do Orquestra.
- Fluxo determinístico (n8n, fila e código resolvem) ou chamada única de modelo.
- Junto com o [[crewai]]: mesma camada; escolha um.
- Para o trabalho de código do dia a dia: ver [[orquestradores-de-agentes]].

## Como usar

1. Escrever o fluxo como diagrama de estados antes (onde para, quem aprova, o que acontece no erro).
2. Comparar num ADR do projeto: máquina de estados própria × LangGraph.js. Se escolher o framework, fixar versão e evitar o LangSmith até ter motivo (tracing por OTel, ver [[langfuse]]).

## Riscos e custos

- **Abstração e churn:** o ecossistema LangChain muda rápido e a depuração passa por camadas do framework.
- **Funil comercial:** LangSmith para tracing, avaliação e deploy.
- **Python-first:** a versão TS fica atrás em exemplos e recursos.

## Ver também

- [[crewai]] · [[autogen]] · [[orquestradores-de-agentes]] · [[openbot-copilotkit]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph), [langgraphjs](https://github.com/langchain-ai/langgraphjs), [langchain](https://github.com/langchain-ai/langchain), [deepagents](https://github.com/langchain-ai/deepagents): metadados, README e releases via `gh api` (lidos em 2026-11-26)
- `~/Projetos/orquestra/README.md` e `package.json` (lidos em 2026-11-26)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 05
