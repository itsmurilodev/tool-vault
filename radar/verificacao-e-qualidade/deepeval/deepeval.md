---
titulo: "DeepEval — testes de app com LLM no estilo pytest, com métricas de agente"
resumo: "Framework Apache-2.0 em Python (com port TypeScript menor) para testar saída de LLM e trajetória de agente com métricas, a maioria por juiz LLM. Concorre com o Promptfoo; a sua stack é TypeScript e não há feature com LLM em produção. Telemetria ligada por padrão. Avaliar só para projeto Python."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, agentes, avaliacao, llm, python]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: verificacao-e-qualidade
natureza: ferramenta
quando_usar: "Gatilho: projeto em Python (de cliente ou um serviço novo) com agente ou feature de LLM em produção que precisa de teste no pytest, incluindo métricas de trajetória (Task Completion, Tool Correctness, MCP Task Completion) que um teste determinístico não cobre."
quando_nao_usar: "Em projeto TypeScript (Encaixe, AsyncHub, Orquestra): use o Promptfoo; junto com o Promptfoo no mesmo projeto; como fonte de verdade no lugar de teste de software; com juiz LLM não calibrado contra revisão humana."
pre_requisito: "Projeto Python com feature de LLM, casos reais com resultado esperado, chave de API de teste com teto e DEEPEVAL_TELEMETRY_OPT_OUT definido."
---

# DeepEval

> **Radar: ⏳ avaliar.** Bom para o que se propõe, mas é Python e concorre com o [[promptfoo]], que encaixa melhor na sua stack TypeScript. O relatório o recomenda como "primeira biblioteca" para o orquestrador, e o Orquestra é TypeScript.

## O que é

`confident-ai/deepeval`: "Pytest para app de LLM". Você escreve casos (`LLMTestCase`) e aplica métricas (G-Eval, Answer Relevancy, Hallucination, Task Completion, Tool Correctness, métricas de MCP); a maior parte usa um LLM como juiz. A empresa por trás vende a plataforma Confident AI (monitoramento de produção). Dados verificados em 2026-11-26:

- Licença **Apache-2.0**; ~19,7 mil estrelas, 2.276 forks, ~351 contribuidores; criado em 2023-08-10.
- Releases: **python-v4.2.4** (2026-09-22) e um port **typescript-v0.9.13** (2026-08-24). O port TS existe, mas é versão 0.x.
- Instalação `pip install -U deepeval` (README).
- **Telemetria:** coleta por padrão; desliga com a variável `DEEPEVAL_TELEMETRY_OPT_OUT` (docs, página de privacidade).

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| Apache 2.0, execução local, `pip install deepeval` | Confere. |
| Métricas Task Completion, Tool/Argument Correctness, G-Eval, Hallucination, MCP Task Completion | Confere no README (Task Completion e MCP Task Completion citadas literalmente). Step Efficiency, Plan Quality/Adherence: não conferi nome a nome [INCERTO]. |
| "Confident AI possui serviços comerciais opcionais" | Confere. |
| "Juízes podem produzir pontuações variáveis ou enviesadas; calibrar com revisão humana" | Correto e importante. |
| "Primeira biblioteca de avaliação a testar" (para o orquestrador) | **Não para você:** o Orquestra é TypeScript/Electron e já usa o Claude Agent SDK; DeepEval é Python-first. Na stack TS, o Promptfoo vem antes. |
| Não citado | Telemetria ligada por padrão. |

## Quando usar

- Projeto Python com agente em produção, quando você precisa medir trajetória (escolheu a ferramenta certa? cumpriu o objetivo?) e não só o texto final.

## Quando não usar

- Projeto TypeScript: [[promptfoo]].
- Para RAG especificamente: [[ragas]] mede recuperação de contexto com mais foco (mas também é Python).
- Como substituto de teste: se dá para verificar por código (schema, status HTTP, teste unitário), verifique por código.

## Como usar

1. Defina `DEEPEVAL_TELEMETRY_OPT_OUT=1` antes do primeiro uso.
2. Comece com asserções determinísticas no pytest; acrescente métrica por juiz só onde não há como verificar por código.
3. Calibre o juiz: 20 a 30 casos com nota humana e compare antes de confiar no limiar.

## Riscos e custos

- Cada métrica por juiz é uma chamada de modelo (custo e variabilidade).
- Funil para a Confident AI (README empurra traces para a plataforma paga).
- Telemetria padrão ligada.

## Ver também

- [[promptfoo]] · [[ragas]] · [[langfuse]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/confident-ai/deepeval](https://github.com/confident-ai/deepeval): metadados, README e releases via `gh api` (lidos em 2026-11-26)
- [deepeval.com/docs/data-privacy](https://deepeval.com/docs/data-privacy): `DEEPEVAL_TELEMETRY_OPT_OUT` (lido em 2026-11-26)
- `~/Projetos/orquestra/package.json`: stack TypeScript com `@anthropic-ai/claude-agent-sdk` (lido em 2026-11-26)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 08
