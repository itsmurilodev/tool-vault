---
titulo: "CrewAI — framework Python de equipes de agentes (Crews) e fluxos (Flows)"
resumo: "Framework MIT só em Python, com Agent, Task, Crew e Flow, e uma plataforma paga (AMP). Concorre com o LangGraph na mesma camada, coleta telemetria anônima por padrão e não encaixa na stack TypeScript nem no Orquestra. Evitar; se um backend precisar de framework de agentes, avaliar o LangGraph."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, framework, python]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Não usar agora. Rever só se um cliente já tiver CrewAI em produção (manutenção) ou se um projeto Python exigir equipe de agentes e o LangGraph tiver sido descartado com motivo."
quando_nao_usar: "Projeto TypeScript; como motor do Orquestra; ao lado do LangGraph; sem CREWAI_DISABLE_TELEMETRY; para etapas determinísticas (código e n8n fazem melhor)."
pre_requisito: "Projeto Python e motivo registrado em ADR para não usar LangGraph ou máquina de estados própria."
---

# CrewAI

> **Radar: ⛔ evitar.** Redundante com o [[langgraph]] (mesma camada), só Python numa stack TypeScript, e telemetria ligada por padrão. Alternativa: LangGraph.js, ou máquina de estados própria.

## O que é

`crewAIInc/crewAI`: framework Python. **Agent** é o especialista, **Task** a unidade de trabalho, **Crew** a equipe, **Flow** o fluxo orientado a eventos com estado, **Guardrail** a validação. A empresa vende o **CrewAI AMP** (deploy gerenciado, observabilidade, governança, suporte). Dados verificados em 2026-11-26:

- Licença **MIT**; ~61,3 mil estrelas, 9.303 forks, ~396 contribuidores; criado em 2023-10-27; release **1.15.45** em 2026-11-24.
- Preço da plataforma (crewai.com/pricing): Basic grátis com **50 execuções de workflow/mês**; Enterprise sob consulta. A página não mostra plano intermediário.
- **Telemetria (docs.crewai.com/en/telemetry):** anônima e ligada por padrão (versões, contagem de agentes e tarefas, nomes de papéis e ferramentas, modelo usado). Com `share_crew` ligado, envia também objetivos, descrições, entradas e saídas. Desliga com `CREWAI_DISABLE_TELEMETRY=true` (ou `OTEL_SDK_DISABLED`).

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| Biblioteca MIT, execução local, plataforma comercial separada | Confere. |
| Agent, Task, Crew, Flow, Guardrail; produção por Flows | Confere no README ("precise, event-driven control through Flows"). |
| "Basic gratuito com 50 execuções mensais" | Confere (50 workflow executions/month). |
| Veredito "Testar para automações empresariais" | **Discordo:** não há projeto Python nem automação que peça equipe de agentes; e testar CrewAI e LangGraph ao mesmo tempo contraria a regra de concorrentes do radar. |
| Não citado | Telemetria padrão ligada, com nomes de papéis e ferramentas. |

## Quando usar

- Manutenção de um projeto de cliente que já usa CrewAI.

## Quando não usar

- Qualquer projeto novo seu (TypeScript).
- Como segundo framework de agentes ao lado do [[langgraph]].

## Como usar

Se for inevitável (cliente): `CREWAI_DISABLE_TELEMETRY=true` no ambiente, `share_crew` desligado, versão fixa.

## Riscos e custos

- Telemetria padrão; com `share_crew`, dado do cliente sai para a CrewAI.
- Plataforma paga empurrada pelo README (AMP).
- Coordenação entre "agentes com papéis" encarece token e depuração mais do que o protótipo sugere (o próprio relatório admite).

## Ver também

- [[langgraph]] · [[autogen]] · [[orquestradores-de-agentes]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI): metadados, README e releases via `gh api` (lidos em 2026-11-26)
- [crewai.com/pricing](https://www.crewai.com/pricing) (lido em 2026-11-26)
- [docs.crewai.com/en/telemetry](https://docs.crewai.com/en/telemetry) (lido em 2026-11-26)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 06
