---
titulo: "Ragas — métricas para avaliar RAG e recuperação de contexto"
resumo: "Biblioteca Python Apache-2.0 (repositório mudou para vibrantlabsai/ragas) com métricas de fidelidade, precisão e cobertura de contexto, e algumas de agente. Só faz sentido com recuperação de contexto em produção, que você não tem; o gatilho é o mesmo do banco vetorial. Telemetria anônima ligada por padrão. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, avaliacao, rag, llm, python]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: verificacao-e-qualidade
natureza: ferramenta
quando_usar: "Gatilho: existe uma feature com recuperação de contexto (busca semântica, chatbot com base de conhecimento, pgvector no Supabase) e a pergunta é se o trecho recuperado é relevante e suficiente, ou se a resposta se apoia nele."
quando_nao_usar: "Sem RAG em produção; para validar código ou execução de agente (teste e CI fazem isso); em projeto TypeScript sem um serviço Python ao lado; como substituto de teste funcional."
pre_requisito: "Feature de RAG implementada (ver banco-de-dados-vetorial), dataset com pergunta, contexto de referência e resposta esperada, e RAGAS_DO_NOT_TRACK=true."
---

# Ragas

> **Radar: ⏳ avaliar.** Ferramenta certa para uma pergunta que você ainda não tem: "a recuperação de contexto está trazendo o trecho certo?". Entra junto com a primeira feature de RAG, não antes.

## O que é

Biblioteca Python de avaliação, nascida para RAG. O repositório `explodinggradients/ragas` hoje redireciona para **`vibrantlabsai/ragas`** (a empresa passou a se chamar VibrantLabs). Dados verificados via `gh api` em 2026-11-26:

- Licença **Apache-2.0**; ~16,4 mil estrelas, 1.856 forks, ~251 contribuidores; criado em 2023-05-08; release **v0.4.4** em 2026-11-14 (ainda 0.x).
- Métricas encontradas no código (`src/ragas/metrics/`): faithfulness, context precision, context recall, answer relevance, factual correctness, tool call accuracy, tool call F1, agent goal accuracy. As citadas pelo relatório existem.
- **Telemetria:** coleta anônima de uso por padrão ("Open Analytics" no README); desliga com `RAGAS_DO_NOT_TRACK=true`.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| Apache 2.0, `pip install ragas`, Python, local/VPS | Confere. |
| Métricas Faithfulness, Context Precision/Recall, Response Relevancy, Factual Correctness, Tool Call Accuracy/F1, Agent Goal Accuracy | Confere (nomes no código; "Response Relevancy" aparece como `answer_relevance`/`answer_relevancy`). |
| Repositório "explodinggradients" | **Mudou:** agora `vibrantlabsai/ragas` (o link antigo redireciona). |
| "Algumas métricas chamam modelos e geram custo" | Confere. |
| Não citado | Telemetria anônima ligada por padrão. |
| Exemplo 2/3 = 66,7% | Conta certa; o próprio relatório avisa que não é a fórmula do Ragas (que pondera ordem). |

## Quando usar

- Primeira feature com busca semântica ou chatbot sobre documentos (mesmo gatilho do [[banco-de-dados-vetorial]]): medir se o contexto recuperado é relevante e suficiente antes de mexer em prompt.

## Quando não usar

- Para medir o "contexto que cada agente recebe" no Orquestra, como sugere o relatório: o Orquestra entrega contexto por arquivo e skill, não por recuperação vetorial; um teste com caso esperado (Promptfoo) mede o resultado final com menos peças.
- Ao lado do [[deepeval]] sem motivo: as métricas de agente se sobrepõem.

## Como usar

1. `RAGAS_DO_NOT_TRACK=true` antes de rodar.
2. Dataset pequeno e real (30 perguntas com contexto de referência) antes de olhar qualquer número.
3. Começar por context recall/precision (recuperação) e só depois faithfulness (geração).

## Riscos e custos

- Métricas por juiz custam chamada de modelo e variam entre execuções.
- Versão 0.x com mudança de organização recente: fixar versão.
- Python numa stack TypeScript: mais um runtime para manter.

## Ver também

- [[deepeval]] · [[promptfoo]] · [[banco-de-dados-vetorial]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas) (antigo explodinggradients/ragas): metadados, README, árvore `src/ragas/metrics/` e releases via `gh api` (lidos em 2026-11-26)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 07
