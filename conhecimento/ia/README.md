# 🧠 IA — conceitos

Teoria de IA e prompt que vale para qualquer modelo. O que a IA **executa** (skills, regras, personas) fica em [agentes](../../agentes/README.md); ferramentas de IA avaliadas ficam no [radar](../../radar/README.md).

## Notas

<!-- INICIO:INDICE (gerado por scripts/gerar-indices.py — não editar à mão) -->

- [Engenharia de contexto e avaliação de agentes — o que vale e o que está exagerado](engenharia-de-contexto-e-avaliacao-de-agentes.md) — Conferência na fonte de três relatórios de 2026-11-26: Prompting 101 (o bloco de prefill não funciona mais desde o Claude 4.6), contexto como ponteiro, structured outputs, prompt caching (números conferem), o '90,2%' multiagente (pesquisa, não código, e 15× tokens), custo por tarefa aprovada e os comandos do Claude Code (/goal, /loop, /schedule, /run, /verify, /run-skill-generator existem).
- [Geração de UI e de app por IA — os três níveis](geracao-de-ui-por-ia.md) — Os três níveis — instalar componente, gerar componente, gerar app — com risco e reversibilidade de cada um.
- [Validação de um orquestrador de agentes — Smart Zone, multiagente, custo por sucesso e protocolo de teste](validacao-de-orquestrador-de-agentes.md) — Relatório de 2026-11-26 sobre como provar que um orquestrador vale mais que um agente único, com as 31 fontes conferidas: Context Rot e a heurística dos 40% (regras de operação, não limiares), o que os estudos de multiagente dizem de verdade (Anthropic, Google, SupervisorAgent, Cognition, MAST, MS-Eval), contabilidade de custo por sucesso, arquitetura adaptativa, hipóteses H01–H10, grupos A–G, matriz de testes T01–T20, esquema de trace e benchmarks.

### Conceitos

- [Prompt Engineering — estudo](conceitos/prompt-engineering.md) — Instruções claras, delimitadores, formato de saída e avaliação iterativa.

<!-- FIM:INDICE -->

---

## Backlog deste domínio

- [ ] Context engineering: janela de contexto, compactação, RAG vs contexto longo
- [ ] Avaliação de saída de LLM — como testar prompt de forma repetível
- [ ] Skill de revisão de arquitetura (citada como "em construção" em `levantamento-requisitos`)
- [ ] Documentar ChatGPT/Codex, Gemini e Antigravity em `agentes/`
