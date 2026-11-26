---
titulo: "Promptfoo — testes e red teaming de prompts e agentes por CLI, agora da OpenAI"
resumo: "CLI MIT em Node para comparar prompts e modelos com asserções e rodar red teaming no CI. Comprado pela OpenAI em 2026, segue MIT e multi-provedor. É a ferramenta de eval que mais combina com a stack TypeScript, mas hoje não há feature com LLM em produção; para skills e plugins, o claude plugin eval nativo vem antes. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, agentes, avaliacao, llm]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: verificacao-e-qualidade
natureza: ferramenta
quando_usar: "Gatilho: um produto (Encaixe, AsyncHub ou projeto de cliente) ganha uma feature que chama API de LLM em produção e cada troca de prompt ou de modelo precisa de regressão com casos fixos; ou um prompt de agente do Orquestra regride e você quer comparar Claude, Codex e Gemini no mesmo conjunto de casos. Primeira escolha de eval na stack TypeScript."
quando_nao_usar: "Para testar skills e plugins do Claude Code (use claude plugin eval ou as evals do skill-creator); ao lado do DeepEval no mesmo projeto; sem casos e critérios escritos antes; como monitoramento de produção (isso é tracing, ver langfuse); red teaming contra sistema de terceiros sem autorização."
pre_requisito: "Uma feature ou agente com prompt versionado, 10 a 30 casos reais com resultado esperado e chave de API de teste com teto de gasto."
---

# Promptfoo

> **Radar: ⏳ avaliar.** Boa ferramenta e a que mais encaixa na sua stack (Node/TypeScript, config declarativa, roda local e no CI), mas falta a dor: nenhum produto seu chama LLM em produção hoje, e para skills e plugins o Claude Code já tem eval nativa.

## O que é

`promptfoo/promptfoo`: CLI e biblioteca em Node que roda um conjunto de casos (prompt + entrada + asserções) contra vários provedores e modelos, mostra a matriz de resultados e falha o CI quando uma asserção quebra. Também faz red teaming (prompt injection, vazamento de dado, jailbreak) e varredura estática de código de app com LLM (`code-scan-action`). Dados verificados via `gh api` em 2026-11-26:

- Licença **MIT** (arquivo `LICENSE`, "Copyright (c) Promptfoo 2025"). Criado em 2023-04-28; ~27,7 mil estrelas, 2.859 forks, ~404 contribuidores (contagem com anônimos), push no mesmo dia.
- Release do pacote principal: **0.126.0** em 2026-11-18 (a "latest" da API é a `code-scan-action-0.2.3`, outro artefato do mesmo repositório). Ritmo de uma a três releases por mês.
- **Aquisição pela OpenAI:** anunciada em 2026-03-09 (blog da OpenAI e post dos fundadores Ian Webster e Michael D'Angelo). O post dizia que o fechamento dependia de condições habituais; o README de hoje já diz "Promptfoo is now part of OpenAI. Promptfoo remains open source and MIT licensed". O post promete manter o suíte open source e o suporte a "uma gama diversa de provedores e modelos" (Anthropic incluída na lista de provedores da documentação). A OpenAI vai usar a tecnologia no Frontier, a plataforma de agentes corporativos dela.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "Testes de prompts e agentes, red teaming, CLI e CI/CD" | Confere (README). |
| "Open source; custo de execução dos modelos" | Confere: MIT; cada caso é uma chamada paga ao provedor (e o juiz, se houver asserção por LLM). |
| "Não é focado em monitoramento contínuo" | Confere: é teste antes do deploy, não tracing de produção. |
| "Confirmar licença" | Feito: MIT. **Faltou no relatório:** a compra pela OpenAI (março de 2026), relevante para quem avalia neutralidade entre provedores. |
| "Comece pelo Promptfoo localmente" | Parcial: para *skills e plugins* do Claude Code, o `claude plugin eval` (Claude Code v2.1.269+) e as evals do skill-creator fazem a comparação com e sem a skill de forma nativa. O Promptfoo vale para prompts de produto e comparação entre provedores. |

## Quando usar

- Feature com LLM em produção num produto seu ou de cliente (classificação de lead no AsyncHub, triagem de mensagem, extração de dado): casos fixos + asserções (`contains`, JSON schema, `llm-rubric`) rodando no CI a cada troca de prompt ou modelo.
- Agente do Orquestra que regrediu depois de mudar o prompt: o mesmo conjunto de casos contra Claude, Codex e Gemini para decidir com número, não com impressão.
- Red teaming de um chatbot de cliente antes de ir ao ar (com autorização escrita do cliente).

## Quando não usar

- Para skills do vault ou plugins do Claude Code: `claude plugin eval init` gera casos e graders, compara com baseline sem plugin e faz gate no CI ([doc](https://code.claude.com/docs/en/plugin-evals)).
- Junto com o [[deepeval]] no mesmo projeto: os dois resolvem "testar saída de LLM com casos"; escolha um por projeto (Promptfoo em TS, DeepEval em Python).
- Sem critério escrito antes: eval sem caso esperado vira opinião automatizada.
- Para ver o que aconteceu em produção: isso é tracing ([[langfuse]]).

## Como usar

1. Escreva os casos primeiro (entrada real anonimizada + resultado esperado), como os cenários de [[prompt-com-cenarios-de-verificacao]].
2. Prefira asserções determinísticas (schema, regex, igualdade) e use juiz LLM só no que não dá para verificar por código.
3. Rode local, depois no CI com teto de gasto na chave de teste.
4. Ao adotar, fixe a versão (`promptfoo@0.126.x`) e leia o changelog: o projeto muda rápido e agora segue o roadmap da OpenAI.

## Riscos e custos

- **Custo:** cada execução é chamada de API (e o juiz é outra). Sem teto, red teaming gasta rápido.
- **Dono:** OpenAI. O MIT garante o fork, mas prioridade de recurso e integração podem favorecer o Frontier.
- **Dado:** casos com dado real de cliente vão para o provedor; use fixture anonimizada (regra de [[correcao-de-bug-com-agentes]]).
- **Telemetria:** não conferi a política de telemetria da CLI nesta leitura: [INCERTO].

## Ver também

- [[deepeval]] · [[ragas]] · [[langfuse]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[prompt-com-cenarios-de-verificacao]] · [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/promptfoo/promptfoo](https://github.com/promptfoo/promptfoo): metadados, `LICENSE`, README e releases via `gh api` (lidos em 2026-11-26)
- [openai.com/blog/openai-to-acquire-promptfoo](https://openai.com/blog/openai-to-acquire-promptfoo) e [promptfoo.dev/blog/promptfoo-joining-openai](https://www.promptfoo.dev/blog/promptfoo-joining-openai/) (post de 2026-03-09, lido em 2026-11-26)
- [Claude Code — Test plugins with evals](https://code.claude.com/docs/en/plugin-evals) (lido em 2026-11-26)
- Relatório "Engenharia de prompts, contexto e agentes de IA" (pesquisa de 2026-11-26), seção 06
