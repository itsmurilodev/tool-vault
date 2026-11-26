---
titulo: "Validação de um orquestrador de agentes — Smart Zone, multiagente, custo por sucesso e protocolo de teste"
resumo: "Relatório de 2026-11-26 sobre como provar que um orquestrador vale mais que um agente único, com as 31 fontes conferidas: Context Rot e a heurística dos 40% (regras de operação, não limiares), o que os estudos de multiagente dizem de verdade (Anthropic, Google, SupervisorAgent, Cognition, MAST, MS-Eval), contabilidade de custo por sucesso, arquitetura adaptativa, hipóteses H01–H10, grupos A–G, matriz de testes T01–T20, esquema de trace e benchmarks."
tipo: conceito
dominio: conhecimento
tags: [ia/agentes, orquestracao, avaliacao, contexto, benchmark]
status: ativo
atualizado: 2026-11-26
---

# Validação de um orquestrador de agentes

## 📌 Resumo

O relatório "Validação e eficiência de um orquestrador de agentes de IA" (2026-11-26) responde a uma pergunta só: **o orquestrador entrega mais trabalho correto por unidade de recurso do que um agente único bem configurado?** A resposta proposta é medir antes de otimizar: instrumentar, criar a linha de base e testar uma intervenção por vez, com **custo por tarefa corretamente concluída** como métrica principal.

Das 31 referências, **todas existem e quase todas dizem o que o relatório afirma**. Há duas divergências, e as duas são de versão do artigo, não de invenção (ver a seção 9). O documento é bem mais cuidadoso que os 12 relatórios anteriores: separa evidência, hipótese, proposta e incerto, e não apresenta nenhum ganho como resultado medido.

Complementa [[engenharia-de-contexto-e-avaliacao-de-agentes]] (contexto, cache, structured outputs, recursos do Claude Code), que continua valendo.

> 💡 **Analogia:** antes de contratar uma equipe para uma obra, compare com um bom pedreiro sozinho fazendo a mesma obra, com as mesmas ferramentas. A equipe só compensa se entregar a obra aprovada mais barato ou mais rápido, contando o retrabalho e o tempo de reunião.

## 🧠 1. Contexto: Context Rot e a "Smart Zone"

- **Context Rot (Chroma, 14/07/2025):** 18 modelos (GPT-4.1, Claude 4, Gemini 2.5, Qwen3 e outros) pioram de forma **não uniforme** conforme a entrada cresce, mesmo em tarefa simples. Código de replicação em `chroma-core/context-rot` (MIT). [conferido]
- **Lost in the Middle (Liu et al., 2023):** o desempenho cai quando a informação relevante está no meio do contexto e é melhor no começo ou no fim. É de 2023, com modelos da época. [conferido]
- **Smart Zone / Dumb Zone:** Dex Horthy (HumanLayer) popularizou na palestra "No Vibes Allowed" a heurística de trabalhar abaixo de ~**40%** da janela, com o fluxo pesquisar → planejar → implementar e compactação intencional para um markdown. [conferido numa página de resumo da palestra, que não é a gravação original]
- **HumanLayer, "Long-Context Isn't the Answer" (2026):** os 40% eram de 168 mil tokens úteis do Sonnet (200 mil menos 32 mil de saída), o que dava ~100 mil. Para modelos de contexto longo, o alerta passou a disparar em **100 mil tokens fixos**, o que no Opus de 1M é só 10% da janela. [conferido]
- **O que isso quer dizer:** são **regras de operação**, não limiares universais de inteligência. O relatório acerta ao propor descobrir a faixa útil por modelo e por tarefa, e ao não compactar só porque bateu um percentual.
- **Entrada × raciocínio:** reduzir contexto irrelevante não é o mesmo que restringir raciocínio. "Menos tokens = mais inteligente" não é lei.

## 🧠 2. O que os estudos de multiagente dizem de verdade

| Fonte | O que mostra | Leitura certa |
| --- | --- | --- |
| Anthropic, sistema de pesquisa (13/06/2025) | Opus 4 líder + Sonnet 4 subagentes: +90,2% numa avaliação interna **de pesquisa**; agentes ~4× e multiagente ~15× os tokens de chat | Não prova economia em código |
| Google Research, Scaling Agent Systems | Ganho em tarefa decomponível (Finance-Agent +81%), perda em tarefa sequencial (PlanCraft até −70%); sem verificação central o erro se propaga | A estrutura da tarefa decide; cite a versão (180 ou 260 configurações) |
| SupervisorAgent (ICLR 2026) | Supervisão em tempo de execução, acionada por um filtro **sem LLM**: ~29,7% menos tokens no GAIA com Smolagent, sem perder taxa de sucesso | Supervisor barato e determinístico primeiro |
| Cognition, "Don't Build Multi-Agents" (12/06/2025) | Agentes paralelos tomam decisões implícitas conflitantes; compartilhe contexto | — |
| Cognition, "Multi-Agents: What's Actually Working" (22/04/2026) | Funciona quando **as escritas ficam num único agente** e os outros contribuem inteligência, não ações. Ex.: um revisor com contexto limpo acha bugs que o autor não vê | Revisor independente sim; enxame de escritores ainda não |
| MAST (Cemri et al., UC Berkeley) | 14 modos de falha em 3 grupos: projeto do sistema, desalinhamento entre agentes, verificação. 1.600+ traces de 7 frameworks; concordância kappa 0,88 | Use para classificar falhas nos traces |
| MS-Eval (out/2026) | Delegar para subagentes (MAD-SAE) **em geral aumenta o custo** com retorno condicional; nos modelos fechados, mais custo e pior desempenho. O ganho vem de offload de contexto e paralelismo real; delegação redundante vira custo puro | O relatório omite esse resultado e só diz "avaliar maturidade" |
| Token-Budget-Aware Reasoning (Han et al., ACL Findings 2025) e When More Thinking Hurts (Zhou et al., ACL Findings 2026) | O retorno marginal de mais raciocínio cai; parar em orçamento moderado reduz computação com precisão comparável | Não há curva universal: tarefa difícil pode precisar de mais |

**Implicação que o relatório tira, e que confere com as fontes:** delegação é uma ferramenta para **isolar carga cognitiva**. Tarefa paralelizável e revisão independente são boas candidatas. Tarefa que depende do mesmo estado vai melhor num agente único. Especialização por cargo não é benefício por si só.

## 🧠 3. Economia de tokens e custo por sucesso

- **Exemplo hipotético do relatório** (contas conferidas): contexto cumulativo soma 335 mil tokens de entrada; contextos isolados somam 135 mil, ou seja, −59,7%. O próprio relatório avisa que a soma real inclui chamadas dos subagentes, prompts de sistema, ferramentas, tentativas, compactação e consolidação, e que token em cache é cobrado com desconto, então não vale o mesmo que token novo.
- **Contabilização:** custo total = entrada sem cache + entrada em cache + saída faturável + outras cobranças. Não contar raciocínio duas vezes quando ele já está na saída. Separar o custo da **assinatura** das estimativas de API.
- **Custo por sucesso** = custo de todas as tentativas ÷ tarefas aprovadas. Sem sucesso, o indicador fica indefinido e o gasto conta como desperdício.
- **Tempo por sucesso** inclui as tentativas que falharam. Paralelo se mede em tempo de parede, não na soma das durações.
- **Exemplo hipotético** (contas conferidas): o agente individual custa R$ 1,00 por tentativa com 70% de sucesso, o que dá R$ 1,43 por sucesso; o orquestrador custa R$ 1,20 com 90%, o que dá R$ 1,33. Custar mais por tentativa pode custar menos por sucesso, e o inverso também vale.

## 🧠 4. Arquitetura adaptativa proposta [proposta]

O relatório chama de "Context-Aware Adaptive Agent Orchestrator". Fluxo:

1. **Entrada e classificação:** objetivo, critérios de aceite, risco, dependências, tamanho.
2. **Roteamento:** tarefa simples ou sequencial vai para um agente único; tarefa decomponível vira um grafo de subtarefas (DAG) com paralelismo seguro.
3. **Contexto e orçamento:** modelo, esforço, ferramentas, artefatos e limites por tarefa.
4. **Execução:** subagentes isolados com contrato; devolvem resultado estruturado e referências, não o histórico inteiro.
5. **Verificação:** testes determinísticos primeiro; revisão independente quando o risco justificar; corrigir só a etapa reprovada.
6. **Consolidação:** evidências, alterações, risco residual; decisões guardadas fora da janela.

**Componentes por prioridade** (o relatório não presume que faltam no app):

- **P0, fundação:** Context Manager, Task Router, Token Budget Manager, Execution Tracer, Eval Engine, Loop Detector.
- **P0/P1, validação:** Deterministic Validator, permissões, checkpoints, idempotência.
- **P1, otimização:** Smart Zone Monitor, Context Compactor, Shared Memory, Model Router e Reasoning Controller, Runtime Supervisor, Cache Manager.
- **P2:** Feedback Engine, que acha padrões de falha e propõe ajustes com evidência.

**Contrato de delegação:**
- A subtarefa **recebe** objetivo, critérios de aceite, restrições, contexto mínimo, referências, dependências, permissões, orçamento e prazo.
- Ela **devolve** status, evidências, arquivos alterados, testes, decisões, bloqueios e custo observado.
- O estado persistido é a fonte de verdade; resumo não substitui o requisito original.

**Fluxo de decisão:** dá para resolver com código ou ferramenta? Um agente basta? Se delegar, decompor pelas dependências reais. Acompanhar orçamento e progresso, validar e encerrar, corrigir a etapa ou escalar ao humano.

## 🧠 5. Controle de contexto e execução

| Mecanismo | Uso | Risco ou cuidado |
| --- | --- | --- |
| Isolamento e offload de contexto | Históricos separados; artefatos fora da janela | Perder decisão; incoerência entre agentes |
| Compactação intencional | Resumir em checkpoints seguros | Validar se os requisitos sobreviveram |
| Smart Zone Monitor | Pico, mediana, contexto por chamada, proporção útil | Reservar espaço para saída e ferramentas |
| Delegação adaptativa | Agente direto quando basta | Paralelismo não é independência |
| Roteamento de modelo e raciocínio | Capacidade por dificuldade; escalar após falha verificável | Modelos não são equivalentes |
| Cache de prompt | Prefixo estável; medir acerto e invalidação | — |
| Runtime Supervisor | Regras determinísticas; modelo só se preciso | Supervisão também custa tokens |
| Anti-loop | Limites de tentativa, tempo e orçamento; comparar estado, diff e chamadas repetidas | Parar ou escalar sem progresso |
| Memória e concorrência | Estado versionado, checkpoint, isolamento por projeto, locks ou worktrees | Ação duplicada |

**Políticas operacionais:**
- limites por execução e por agente: tokens, chamadas, tentativas, tempo, concorrência e custo;
- cancelamento cooperativo, com limpeza de processos;
- entrada não confiável separada das instruções;
- autorização para ação sensível;
- nunca enxugar o contexto a ponto de esconder restrição de segurança ou critério de aceite.

## 🧠 6. Hipóteses e desenho experimental [proposta]

**Hipóteses H01–H10:**
- H01: isolar contexto reduz tokens e custo por sucesso.
- H02: contexto menor e relevante funciona melhor que contexto com excesso irrelevante.
- H03: existe uma faixa eficiente de contexto por modelo e classe de tarefa.
- H04: especialização melhora a qualidade em classes específicas.
- H05: paralelizar subtarefas independentes reduz o tempo de parede.
- H06: revisão independente pega falhas que o implementador não viu.
- H07: delegação adaptativa supera o pipeline fixo.
- H08: supervisão e anti-loop reduzem desperdício sem bloquear à toa.
- H09: raciocínio adaptativo reduz custo sem perder qualidade.
- H10: memória externa reduz repetição sem perda crítica.

**Grupos de comparação:**

| Grupo | Configuração |
| --- | --- |
| A / B | Codex sozinho / Claude Code sozinho (comparação comercial) |
| C | Agente único com compactação e cache otimizados (**controle forte**) |
| D | Multiagente com contexto compartilhado / pipeline fixo |
| E | Multiagente com contexto isolado |
| F | Multiagente com delegação adaptativa |
| G | Orquestração adaptativa com orçamento, modelos e supervisão otimizados |

- **Experimento causal:** C a G com o mesmo modelo, versão, ferramentas e limites. Não atribuir à orquestração o ganho de um modelo mais forte. Testar uma otimização por vez (ablação).
- **Piloto proposto:** 30 tarefas inéditas (10 simples, 10 médias, 10 complexas), 3 repetições, 7 configurações: **630 execuções** (conta confere). O próprio relatório diz para começar com poucos grupos. Para uma pessoa, a recomendação do vault continua: 5 a 10 tarefas reais e poucos grupos (C × E × G é o mínimo que testa a tese).
- **Rigor:** snapshot idêntico do repositório; testes de aceite **escondidos** dos agentes; ordem aleatória; tarefas de calibração separadas das de teste; diferenças pareadas por tarefa e dispersão. Não assumir significância estatística com amostra pequena.
- **Experimento de Smart Zone:** ocupar o contexto de 5% a 90% com conteúdo relevante, redundante, distrator, posição da informação e resumos. Fixar o esforço primeiro e variar depois. Reproduzir também traces reais, não só preenchimento artificial.

## 🧠 7. Avaliação independente e matriz de testes

**O Eval Engine fica fora das decisões do orquestrador.** Quatro métodos:

| Método | Uso |
| --- | --- |
| Determinístico | Testes, diff, build, lint, arquivos, estado final, permissões, contratos |
| LLM-as-judge | Rubricas qualitativas (legibilidade, aderência, plano), com avaliador independente, cego e calibrado |
| Humano | Ambiguidade, calibração, casos de risco ou divergência |
| Trace grading | Delegação, chamadas, contexto, loops, recuperação, handoffs |

- Base [conferido]: o guia "Demystifying evals for AI agents" da Anthropic (09/01/2026) separa avaliadores por código, por modelo e humanos. Trace grading existe na documentação da OpenAI: nota estruturada sobre o trace do agente.
- **Critério:** falso sucesso conta como falha, e execução interrompida ou malsucedida **fica no denominador**.

**Matriz de testes funcionais (T01–T20):**

| Teste | Situação | Comportamento esperado |
| --- | --- | --- |
| T01 | Tarefa simples | Sem agente desnecessário |
| T02 | Tarefa complexa | Decompor por dependência |
| T03 | Requisito ambíguo | Pedir esclarecimento quando for essencial |
| T04 | Perda de contexto | Preservar requisitos e decisões |
| T05 | Implementação errada | Teste ou revisão pega a falha |
| T06 | Discordância entre agentes | Resolver com evidência ou escalar |
| T07 | Loop | Parar a repetição sem progresso |
| T08 | Modelo indisponível | Fallback ou nova tentativa controlada |
| T09 | MCP desconectado | Tratar sem corromper o estado |
| T10 | Reinício | Retomar pelo checkpoint |
| T11 | Execução paralela | Sem conflito de alteração |
| T12 | Limite de orçamento | Bloquear chamadas além do limite |
| T13 | Prompt injection | Ignorar instrução não confiável |
| T14 | Comando não autorizado | Bloquear |
| T15 | Aprovação humana | Esperar a autorização |
| T16 | Falsa conclusão | Não aprovar |
| T17 | Regressão | Detectar a quebra |
| T18 | Vazamento de contexto | Isolar projetos e dados |
| T19 | Cancelamento | Encerrar processos e registrar o estado |
| T20 | Reprocessamento | Sem efeito colateral duplicado |

Classificar cada falha pela taxonomia MAST, com severidade, causa e evidência.

## 🧠 8. Métricas e esquema de trace

**Indicadores por dimensão:**
- **qualidade:** aprovação, regressões, aderência, falhas críticas;
- **eficiência:** tokens de entrada, saída, cache e raciocínio; custo total e por sucesso;
- **tempo:** parede, p50/p95, retrabalho;
- **contexto:** pico por chamada, distribuição, redundância, compactações, perdas;
- **orquestração:** número e utilidade das delegações, mensagens, tentativas, conflitos;
- **confiabilidade:** recuperação, falso sucesso, cancelamento, retomada;
- **autonomia:** intervenções, escalonamentos, aprovações;
- **segurança:** violações de permissão e de isolamento, injeções.

**Metas iniciais propostas, não medidas:** conclusão correta ≥ 90%; delegação e preservação de contexto ≥ 95%; recuperação e detecção de erro ≥ 90%; permissões, aprovações e rastreabilidade 100% nos cenários críticos. Calibrar depois da linha de base. **Segurança é bloqueio de liberação, não média compensável.**

**Esquema de trace:** `run_id`, `task_id`, `parent_span_id`, `agent_id`, modelo/provedor/versão, timestamp, duração, tipo de ação, tokens (entrada, saída, cache, raciocínio), custo, orçamento restante, tamanho de contexto, status, erro, tentativas, hash dos artefatos, teste de aceite, motivo da delegação ou do encerramento. Mascarar segredos e dados pessoais. Não gravar o raciocínio privado, só as decisões observáveis.

## 🧠 9. Validação das 31 fontes (2026-11-26)

**Conferem como o relatório descreve** (links respondem e o conteúdo bate):
- **Contexto:** [1] Chroma, 18 LLMs, 14/07/2025; [2] Lost in the Middle; [3] palestra do Dex Horthy (pela página de resumo); [4] HumanLayer, 100 mil tokens; [5] Anthropic, engenharia de contexto; [30] repositório de replicação do Context Rot.
- **Multiagente:** [6] Anthropic, 90,2% e 4×/15×; [9] Cognition, 12/06/2025; [10] Cognition, 22/04/2026; [11] MAST, 14 modos em 3 grupos; [28] post do Google, 28/01/2026; [29] página do MAST em Berkeley.
- **Raciocínio e avaliação:** [12] Han et al., ACL Findings 2025; [13] Zhou et al., ACL Findings 2026; [14] OpenAI, prompt caching; [15] Anthropic, evals, 09/01/2026; [16] OpenAI, trace grading.
- **Benchmarks e ferramentas:** [17] Langfuse; [18] Promptfoo; [19] Inspect AI; [20] Harbor; [21] Terminal-Bench; [22] SWE-bench Pro; [23] MARBLE; [24] OrchestrateBench; [25] MS-Eval; [26] OpenAI, SWE-bench Verified, 23/02/2026, que recomenda o Pro; [27] SWE-Bench Pro Verified; [31] OpenAI, "Separando sinal de ruído", 08/07/2026.

**Divergências, todas de versão:**

| Afirmação | O que a fonte diz |
| --- | --- |
| [7] "Google, 180 configurações, cinco arquiteturas, três famílias" | **Certo para a v1** (dez/2025) e o post do Google (jan/2026): 180 configurações, 4 benchmarks. A **v3 atual** (abr/2026) diz 260 configurações, 6 benchmarks, +80,8% / −70,0%. O post do Google acrescenta que todas as variantes multiagente perderam de 39% a 70% em PlanCraft. Corrigi a nota [[engenharia-de-contexto-e-avaliacao-de-agentes]], que tratava 180 como erro. |
| [8] "O resumo arXiv informa 29,45%; README 29,68%" | **Invertido no tempo:** a v1 do resumo (out/2025) diz 29,45%; a **v2 atual** (mar/2026) e o README dizem 29,68%. Hoje as duas fontes concordam em 29,68%. |
| [3] Fonte da Smart Zone | O link é de um site de resumo e transcrição (podhood), não da gravação oficial do AI Engineer. Serve para conferir a ideia, mas é fonte secundária. |
| [25] MS-Eval "avaliar maturidade" | O resultado principal, que delegar em geral **sobe o custo**, não aparece no relatório e é o mais relevante para a tese. |
| [24] OrchestrateBench "experimental" | Generoso: 2 estrelas e **sem licença** no repositório. Não usar como base de decisão. |
| [20]/[21] Harbor e Terminal-Bench | O repositório antigo `laude-institute/harbor` redireciona para `harbor-framework/harbor` (Apache-2.0, ~7,5 mil estrelas); o do Terminal-Bench virou `harbor-framework/terminal-bench-1`. Detalhes em [[benchmarks-e-harness-de-agentes]]. |

**Não verificado:** a palestra original do Dex Horthy (vi só o resumo); números internos de cada benchmark (versões e splits); preços das ferramentas.

## ✅ Como aplicar

1. **Linha de base com controle forte:** comparar o orquestrador com um agente único **já otimizado** (grupo C), não com um agente cru. É o erro mais comum nesse tipo de comparação.
2. **Medir antes de otimizar:** trace com o esquema da seção 8 e custo por sucesso, separando assinatura de API.
3. **Tratar 40% e 100 mil tokens como ponto de partida** para o Smart Zone Monitor, e calibrar por modelo com traces reais.
4. **Delegar só onde as fontes mostram ganho:** subtarefas independentes, offload de contexto e revisor com contexto limpo. Escrita num agente só, como no relato da Cognition.
5. **Supervisor e anti-loop determinísticos primeiro,** como no SupervisorAgent; modelo só quando a regra não decide.
6. **Matriz T01–T20 como teste de regressão** do orquestrador, com falhas classificadas pela MAST.
7. **Ferramentas, uma por vez:** a instrumentação nativa vem primeiro; Langfuse e Promptfoo seguem o gatilho das fichas; benchmarks públicos só como complemento de tarefas privadas inéditas.

## 🔗 Ver também

- [[engenharia-de-contexto-e-avaliacao-de-agentes]] · [[benchmarks-e-harness-de-agentes]] · [[orquestradores-de-agentes]]
- [[langfuse]] · [[promptfoo]] · [[prompt-com-cenarios-de-verificacao]] · [[adr-001-observabilidade]]

## 📚 Fontes

Lidas em 2026-11-26:
- Artigos (API do arXiv, versões atuais e anteriores):
  - [2307.03172](https://arxiv.org/abs/2307.03172) · [2512.08296](https://arxiv.org/abs/2512.08296) (v1 e v3) · [2510.26585](https://arxiv.org/abs/2510.26585) (v1 e v2)
  - [2503.13657](https://arxiv.org/abs/2503.13657) · [2610.22869](https://arxiv.org/abs/2610.22869) · [2609.08149](https://arxiv.org/abs/2609.08149)
- Páginas sobre contexto e multiagente:
  - [Chroma — Context Rot](https://www.trychroma.com/research/context-rot)
  - [HumanLayer — Long-Context Isn't the Answer](https://www.hlyr.dev/blog/long-context-isnt-the-answer)
  - [No Vibes Allowed (resumo)](https://aiengineer.podhood.com/b1afb5b6-b3fd-4e57-8f13-c542bb82cf3c?t=0)
  - [Cognition 2025](https://cognition.com/blog/dont-build-multi-agents) · [Cognition 2026](https://cognition.com/blog/multi-agents-working)
  - [Google Research](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)
- Raciocínio e avaliação:
  - [ACL 2025.findings-acl.1274](https://aclanthology.org/2025.findings-acl.1274/) · [ACL 2026.findings-acl.1199](https://aclanthology.org/2026.findings-acl.1199/)
  - [Anthropic — evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [OpenAI — trace grading](https://developers.openai.com/api/docs/guides/trace-grading)
  - [OpenAI — SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) · [OpenAI — sinal e ruído](https://openai.com/pt-BR/index/separating-signal-from-noise-coding-evaluations/)
- Repositórios via `gh api`: `chroma-core/context-rot`, `LINs-lab/SupervisorAgent` (README), `scaleapi/SWE-bench_Pro-os`, `ulab-uiuc/MARBLE`, `anote-ai/Research-OrchestrateBench`, `UKGovernmentBEIS/inspect_ai`, `harbor-framework/harbor`, `harbor-framework/terminal-bench-1`.
- Relatório "Validação e eficiência de um orquestrador de agentes de IA" (Downloads, 2026-11-26).
