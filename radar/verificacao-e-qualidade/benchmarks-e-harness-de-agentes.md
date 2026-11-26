---
titulo: "Benchmarks e harness de agentes — Inspect AI, Harbor, Terminal-Bench, SWE-bench Pro, MARBLE, MS-Eval e MAST"
resumo: "Ferramentas citadas no relatório de validação do orquestrador (2026-11-26), conferidas no GitHub e nas fontes: benchmark público serve de complemento a tarefas privadas inéditas, nunca de prova principal. Harbor e Inspect AI só quando existir um conjunto de tarefas próprio para rodar em sandbox; MAST como vocabulário de falhas; OrchestrateBench fora (sem licença)."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, agentes, avaliacao, benchmark, comparacao]
status: ativo
atualizado: 2026-11-26
---

# Benchmarks e harness de agentes

## 📌 Resumo

Para validar um orquestrador, **o benchmark que importa é o seu**: 5 a 10 tarefas reais e inéditas, com teste de aceite escondido do agente. Benchmarks públicos medem outra coisa (modelo × agente em repositórios de terceiros) e sofrem com contaminação: a OpenAI deixou de reportar o SWE-bench Verified em 23/02/2026 por isso. Um **harness** (o programa que sobe a tarefa num ambiente isolado, roda o agente e corre os testes) só vale a pena quando esse conjunto próprio existir.

> 💡 **Analogia:** o benchmark público é a prova do vestibular, boa para comparar candidatos em geral. O seu conjunto de tarefas é o teste prático da vaga: é ele que diz se a pessoa serve para o seu trabalho.

Contexto e método em [[validacao-de-orquestrador-de-agentes]].

## 📋 Uma linha por ferramenta

| Ferramenta | O que é (conferido em 2026-11-26) | Veredito |
| --- | --- | --- |
| **Inspect AI** | Framework de avaliação do AI Security Institute do Reino Unido (`UKGovernmentBEIS/inspect_ai`), Python, MIT, ~3,3 mil ★, v0.3.292. Tarefas, datasets, solvers, scorers e agentes | ⏳ avaliar. Python, enquanto o orquestrador é TypeScript; vale como **referência do formato** tarefa → solver → scorer. Concorre com o Harbor: escolher um |
| **Harbor** | Harness para tarefas de agente em sandbox, dos autores do Terminal-Bench (`harbor-framework/harbor`; o antigo `laude-institute/harbor` redireciona), Python, Apache-2.0, ~7,5 mil ★, v0.27.0 de 2026-11-21. `uv tool install harbor` | ⏳ avaliar. Gatilho: conjunto próprio de tarefas pronto e a necessidade de rodar o mesmo conjunto contra vários agentes de forma reproduzível |
| **Terminal-Bench** | Benchmark de tarefas reais de terminal. A organização tem vários repositórios (`terminal-bench-1`, Apache-2.0, ~2,6 mil ★; `terminal-bench-2`, `terminal-bench-2-1`, `terminal-bench-science`) | ⏳ avaliar, como complemento. Fixar a versão: o relatório não diz qual |
| **SWE-bench Pro** | Benchmark da Scale AI com problemas de engenharia em repositórios (`scaleapi/SWE-bench_Pro-os`, MIT). A OpenAI recomenda o Pro no lugar do Verified (23/02/2026) | ⏳ avaliar, como referência de mercado. O **SWE-Bench Pro Verified** (arXiv 2609.08149) achou vazamento de solução e testes mal escopados no próprio Pro: fixar versão e split |
| **MultiAgentBench / MARBLE** | Colaboração e competição entre agentes (`ulab-uiuc/MARBLE`, ACL 2025, MIT, ~320 ★) | ⏳ avaliar. Só se a pergunta for coordenação entre agentes em si |
| **MS-Eval** | Benchmark de delegação a subagentes em cenários com muito MCP (arXiv 2610.22869, out/2026; `LINs-lab/MS-Eval`, MIT, 6 ★) | ⏳ ler o artigo, que tem o resultado útil (delegar em geral **sobe o custo**); não rodar ainda: projeto de 2 meses |
| **OrchestrateBench** | Roteamento, recuperação e propagação de falhas (`anote-ai/Research-OrchestrateBench`) | ⛔ evitar. 2 ★ e **sem licença** no repositório |
| **MAST** | Taxonomia de 14 modos de falha em 3 grupos (Cemri et al., UC Berkeley; 1.600+ traces anotados) | ✅ usar como **vocabulário** para classificar falhas nos traces. Não é benchmark de eficiência |
| Langfuse / Promptfoo | Tracing e testes de regressão | Ver as fichas [[langfuse]] e [[promptfoo]] |

## 🧭 Qual usar

```mermaid
flowchart TD
    Q0{"Já existe um conjunto próprio<br/>de 5 a 10 tarefas com teste de aceite?"} -- "não" --> A["Criar esse conjunto primeiro<br/>(nenhuma ferramenta)"]
    Q0 -- "sim" --> Q1{"Precisa rodar contra vários<br/>agentes, isolado e repetível?"}
    Q1 -- "não" --> B["Script próprio + trace"]
    Q1 -- "sim" --> C["Harbor OU Inspect AI (um só)"]
    C --> D["Benchmark público só como<br/>complemento, com versão fixa"]
```

**Regra de concorrência:** Harbor e Inspect AI fazem o mesmo papel de harness. Use um. Os benchmarks públicos não substituem o conjunto próprio.

## ⚠️ Cuidados

- **Contaminação:** problemas de repositório aberto estão no treino dos modelos. Um bom número no benchmark público não prova nada sobre o seu código.
- **Versão:** cite o benchmark com versão e split. O "Pro" e o "Pro Verified" dão números diferentes para o mesmo modelo.
- **Custo:** cada execução de benchmark consome a janela de uso. Comece por poucos grupos.

## 🔗 Ver também

- [[validacao-de-orquestrador-de-agentes]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## 📚 Fontes

- `gh api` de `UKGovernmentBEIS/inspect_ai`, `harbor-framework/harbor`, `harbor-framework/terminal-bench-1`, `scaleapi/SWE-bench_Pro-os`, `ulab-uiuc/MARBLE`, `LINs-lab/MS-Eval` e `anote-ai/Research-OrchestrateBench` (2026-11-26)
- [inspect.aisi.org.uk](https://inspect.aisi.org.uk/) · [harborframework.com](https://harborframework.com/) · [tbench.ai](https://www.tbench.ai/) (2026-11-26)
- [OpenAI — Why SWE-bench Verified no longer measures frontier coding capabilities](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) (23/02/2026)
- [arXiv 2609.08149 — SWE-Bench Pro Verified](https://arxiv.org/abs/2609.08149) · [arXiv 2610.22869 — MS-Eval](https://arxiv.org/abs/2610.22869) · [arXiv 2503.13657 — MAST](https://arxiv.org/abs/2503.13657)
- Relatório "Validação e eficiência de um orquestrador de agentes de IA" (2026-11-26), seção 10
