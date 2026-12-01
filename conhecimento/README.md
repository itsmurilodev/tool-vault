# 📚 Conhecimento

> O que eu estudo, decido e uso como padrão de trabalho. Avaliação de ferramenta **não** fica aqui: vai para o [radar](../radar/README.md).

| Pasta | O que tem |
| --- | --- |
| `perfil/` | Meu modus operandi e o que espero dos agentes |
| `engenharia/` | Clean code, qualidade automatizada, portão de adoção de ferramenta, convenções de GitHub (`ferramentas/`) e como operar infra (`infra/`) |
| `ia/` | Conceitos de IA e prompt que valem para qualquer modelo |
| `estudos/` | Faculdade e cursos |

## 📚 Índice

<!-- INICIO:INDICE (gerado por scripts/gerar-indices.py — não editar à mão) -->

### Engenharia

- [Clean Code — estudo](engenharia/clean-code.md) — Legibilidade, nomes, responsabilidade única, duplicação, tratamento de erro e overengineering.
- [Documentos obrigatórios antes de codar — PRD, TRD, fluxo, UI/UX, schema e plano](engenharia/documentos-pre-codigo.md) — Os 6 documentos que todo projeto ou módulo novo precisa ter antes da primeira linha de código, em que ordem, o que cada um decide e o que fica de fora.
- [Ecossistema de UI copy-paste — componentes, ícones e movimento](engenharia/bibliotecas-de-ui.md) — shadcn como núcleo, catálogos (Cult UI, Skiper UI, 21st.dev, coss ui), ícones Phosphor, Animista e princípios de movimento.
- [Portão de adoção de ferramenta](engenharia/adocao-de-ferramenta.md) — Como avaliar ferramenta nova, principalmente a que veio de conteúdo viral, antes de colocar no stack.
- [Qualidade automatizada — lint, código morto, testes e contrato de arquitetura](engenharia/qualidade-automatizada.md) — Biome, Knip, Playwright, Codecov, Stryker e contrato de arquitetura, em ordem de adoção por custo.

### Engenharia › Ferramentas › GitHub

- [Fluxo Issue → PR → commit padronizado](engenharia/ferramentas/github/fluxo-issue-pr.md) — Disciplina de fluxo, Conventional Commits e commitlint — custo zero, alto retorno.
- [Padrão de nomes de repositórios GitHub](engenharia/ferramentas/github/padrao-de-repositorios.md) — Prefixos oficiais e formato `<contexto>-<projeto>-<tipo>` em kebab-case.

### IA & Agentes

- [Engenharia de contexto e avaliação de agentes — o que vale e o que está exagerado](ia/engenharia-de-contexto-e-avaliacao-de-agentes.md) — Conferência na fonte de três relatórios de 2026-11-26: Prompting 101 (o bloco de prefill não funciona mais desde o Claude 4.6), contexto como ponteiro, structured outputs, prompt caching (números conferem), o '90,2%' multiagente (pesquisa, não código, e 15× tokens), custo por tarefa aprovada e os comandos do Claude Code (/goal, /loop, /schedule, /run, /verify, /run-skill-generator existem).
- [Geração de UI e de app por IA — os três níveis](ia/geracao-de-ui-por-ia.md) — Os três níveis — instalar componente, gerar componente, gerar app — com risco e reversibilidade de cada um.
- [Padrão de pedido por tipo de tarefa (proposta para testar)](ia/padrao-de-pedido-por-tipo-de-tarefa.md) — Proposta de um modelo de pedido único (objetivo, contexto, entregável e formato, pronto quando, autochecagem, fora do escopo) com o preenchimento típico de 7 tipos de tarefa, para o Murilo aprovar e testar com agentes. *(rascunho)*
- [Validação de um orquestrador de agentes — Smart Zone, multiagente, custo por sucesso e protocolo de teste](ia/validacao-de-orquestrador-de-agentes.md) — Relatório de 2026-11-26 sobre como provar que um orquestrador vale mais que um agente único, com as 31 fontes conferidas: Context Rot e a heurística dos 40% (regras de operação, não limiares), o que os estudos de multiagente dizem de verdade (Anthropic, Google, SupervisorAgent, Cognition, MAST, MS-Eval), contabilidade de custo por sucesso, arquitetura adaptativa, hipóteses H01–H10, grupos A–G, matriz de testes T01–T20, esquema de trace e benchmarks.

### IA & Agentes › Conceitos

- [Modelo de prompt em 10 blocos](ia/conceitos/modelo-de-prompt-em-10-blocos.md) — Template para copiar, exemplo de conferência de nota fiscal contra pedido de compra e nove casos de teste com veredito esperado.
- [Prompt Engineering — estudo](ia/conceitos/prompt-engineering.md) — Instruções claras, delimitadores, formato de saída e avaliação iterativa.

### Perfil & Modus Operandi

- [Modus Operandi — Como o Murilo Trabalha](perfil/modus-operandi.md) — Diretrizes de engenharia, princípios inegociáveis e postura esperada de agentes de IA.

<!-- FIM:INDICE -->
