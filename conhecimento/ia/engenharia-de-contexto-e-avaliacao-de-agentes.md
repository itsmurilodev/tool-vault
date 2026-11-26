---
titulo: "Engenharia de contexto e avaliação de agentes — o que vale e o que está exagerado"
resumo: "Conferência na fonte de três relatórios de 2026-11-26: Prompting 101 (o bloco de prefill não funciona mais desde o Claude 4.6), contexto como ponteiro, structured outputs, prompt caching (números conferem), o '90,2%' multiagente (pesquisa, não código, e 15× tokens), custo por tarefa aprovada e os comandos do Claude Code (/goal, /loop, /schedule, /run, /verify, /run-skill-generator existem)."
tipo: conceito
dominio: conhecimento
tags: [ia/agentes, prompt-engineering, avaliacao, contexto]
status: ativo
atualizado: 2026-11-26
---

# Engenharia de contexto e avaliação de agentes

## 📌 Resumo

Os três relatórios de 2026-11-26 (prompts e agentes; ferramentas e arquitetura; agentes e verificação) acertam a tese: **medir antes de otimizar, contexto mínimo suficiente, verificação por evidência e parada por limite externo**, e a unidade certa é o **custo por tarefa aprovada**, não o número de agentes. Erram em detalhes que mudam decisão: tratam como atual um bloco de prompt que a API não aceita mais, citam o "90,2%" da Anthropic fora do contexto, recomendam bibliotecas Python para um orquestrador TypeScript e escrevem "o orquestrador" sem ter lido o Orquestra.

> 💡 **Analogia:** um restaurante. Contexto é a mise en place: o cozinheiro precisa dos ingredientes do prato que vai fazer, não da despensa inteira na bancada. Avaliação é provar o prato antes de sair, com a mesma colher toda vez. E custo por tarefa aprovada é o custo por prato que o cliente **aceitou**, contando os que voltaram.

As ferramentas citadas têm ficha própria: [[promptfoo]], [[deepeval]], [[ragas]], [[langfuse]], [[langgraph]], [[crewai]], [[autogen]], [[superpowers]], [[ralph-loop]], [[emil-kowalski-skills]], [[taste-skill]], [[impeccable]].

## 🧠 1. Prompting 101 (os "10 blocos")

**O que é, conferido:** palestra "Prompting 101 | Code w/ Claude", canal oficial da Anthropic no YouTube. A descrição diz que foi apresentada no Code w/ Claude em **22 de maio de 2025**, em São Francisco, por Hannah Moran e Christian Ryan (Applied AI da Anthropic); o vídeo foi publicado em 31 de julho de 2025. A data "maio de 2025" do relatório confere. Não assisti à palestra; o exemplo do formulário de acidente de carro vem do relatório: [INCERTO].

**De onde vêm os 10 blocos:** a mesma estrutura está no capítulo 9 do tutorial oficial `anthropics/prompt-eng-interactive-tutorial` ("Complex Prompts from Scratch"): papel `user`, contexto da tarefa, tom, descrição detalhada e regras, exemplos, dados de entrada, pedido imediato, "pensar passo a passo", formato da saída e **prefill da resposta**. A lista do relatório é uma variação (troca "papel user" e "pensar" por "documentos de fundo" e "histórico"). O tutorial avisa: "nem todo prompt precisa de todos os elementos".

**O que está errado ou velho:**

- **O bloco 10 (início da resposta / prefill) não funciona nos modelos atuais.** A documentação de boas práticas diz que, a partir dos modelos Claude 4.6, prefill na última mensagem do assistente **não é mais suportado** e a requisição retorna erro. O relatório só diz "evitar prefill incompatível". O substituto é structured outputs (seção 4) ou instrução clara no turno do usuário.
- **"Pensar passo a passo"** não é bloco para modelos com raciocínio adaptativo; a sua skill já diz isso.

**O que vale:** separar a parte **estável** (papel, regras, documentos, exemplos) da **dinâmica** (dados e pedido de agora). Isso serve a duas coisas: versionar e testar o template, e permitir cache de prefixo. E pôr documentos longos **no topo**, antes da pergunta e das instruções (doc de boas práticas: "melhora o desempenho em todos os modelos").

**Comparação com a skill `prompt-engineering-agente`:** já cobre XML, contexto como ponteiro, cenários de verificação, portão de nível (completo, compacto, nenhum) e não pedir "pense passo a passo" a modelo com raciocínio nativo. Três lacunas pequenas, **não aplicadas aqui** (alteração de skill exige pedido): (1) a doc recomenda **3 a 5 exemplos** variados quando há few-shot, e a skill fala em 1 ou 2 para formato; (2) não menciona pôr documento longo no topo; (3) não diz que prefill está fora.

## 🧠 2. Engenharia de contexto

Fonte: post "Effective context engineering for AI agents" da Anthropic (29/09/2025). As estratégias que o relatório lista conferem: recuperação sob demanda (just-in-time), compactação, notas externas (memória) e subagentes com contexto isolado.

- **Vale:** "o menor contexto **suficiente**, não o menor absoluto" (frase do próprio relatório, correta). É o que [[prompt-com-cenarios-de-verificacao]] já pratica com "ponteiro com motivo" e o pstack com `principle-guard-the-context-window`.
- **Vale:** CLAUDE.md enxuto. A doc do Claude Code recomenda **menos de 200 linhas por arquivo** e mover regra de parte do código para regras por caminho; e diz que o que precisa acontecer **sempre** deve ser hook, regra de bloqueio ou configuração gerenciada, porque o CLAUDE.md é diretriz e o modelo pode decidir que ela não se aplica.
- **Exemplo do ERP (120 mil → 27 mil tokens, 77,5%):** a conta está certa, e o próprio relatório admite que é simulação. Não é economia medida.
- **"Lost in the Middle"** (arXiv 2307.03172): citação correta, mas é um estudo de 2023 com modelos da época; vale como cautela, não como número para os modelos atuais.

## 🧠 3. Structured outputs

Conferido em platform.claude.com (2026-11-26): o campo da API é `output_config.format` com `type: "json_schema"` (o `output_format` é nome de argumento do SDK Python); recurso **estável** em Opus 5.5, Sonnet 5.5, Haiku 5.5 e anteriores listados. Esquemas com recursão, `oneOf`, `not`, `minimum`/`maximum`, `minLength`/`maxLength` e `additionalProperties` diferente de `false` **retornam erro 400**. Daí a recomendação do relatório, que está certa: o schema garante a forma, não a regra de negócio; valide com Zod (TypeScript) depois, e deixe o **código** decidir o próximo passo, não o texto do modelo.

## 🧠 4. Prompt caching

Conferido na doc de prompt caching (2026-11-26):

| Item | Relatório | Fonte |
| --- | --- | --- |
| Mínimo cacheável em Opus 5.5 e Sonnet 5.5 | 512 tokens | Confere (Haiku 5.5 também 512). |
| Escrita 5 min / 1 h | 1,25× / 2× | Confere. TTL padrão 5 min, renovado a cada uso. |
| Leitura | 0,05× | Confere para Opus 5.5 e Sonnet 5.5; o padrão dos outros modelos é 0,1×. |
| Simulação (US$ 34,00 → US$ 17,40, 48,8%) | — | Refiz a conta: confere com as hipóteses dele (90% de acerto, US$ 2/M entrada, US$ 10/M saída). |

**Para você:** isso importa em feature de produto que chama a API. No Orquestra, os agentes rodam como Claude Code por assinatura, e o próprio Claude Code cuida do cache; o que você controla é manter o prefixo estável (CLAUDE.md e skills que não mudam a cada sessão).

## 🧠 5. Multiagente: o "90,2%" e o custo em tokens

Post original: "How we built our multi-agent research system", Anthropic, **13 de junho de 2025**.

- **O que diz:** o sistema multiagente (Opus 4 como líder, Sonnet 4 como subagentes) superou o Opus 4 sozinho em **90,2% na avaliação interna de pesquisa** da Anthropic.
- **O preço:** agentes usam ~**4×** mais tokens que chat, e sistemas multiagente ~**15×** mais que chat. Na BrowseComp, **o uso de tokens sozinho explicou 80% da variância** de desempenho, ou seja, boa parte do ganho é gastar mais.
- **Onde não serve, segundo a própria Anthropic:** domínios em que todos os agentes precisam do mesmo contexto, e "a maioria das tarefas de código tem menos partes realmente paralelizáveis que pesquisa".
- **Veredito sobre o relatório:** os números estão citados certos e o relatório até avisa para não extrapolar. O erro é de uso: a tabela final ainda dá "Multiagentes: Alta*" para desenvolvimento. Para código, o próprio post é argumento **contra** multiagente por padrão.

**"Towards a Science of Scaling Agent Systems"** (arXiv 2512.08296, dez/2025): o relatório fala em "estudo do Google sobre 180 configurações". **Os dois números existem, em versões diferentes** (reconferido em 2026-11-26): a v1 do artigo (dez/2025) e o post do Google Research (28/01/2026) dizem **180 configurações e 4 benchmarks** (Finance-Agent +81%, PlanCraft −70%); a v3 (abr/2026, a atual) diz **260 configurações, 6 benchmarks**, 5 arquiteturas e 3 famílias de modelo, com variação de **+80,8%** (raciocínio financeiro decomponível) a **−70,0%** (planejamento sequencial) contra o agente único, e que arquiteturas sem verificação centralizada propagam mais erro. Cite sempre a versão. A afiliação ao Google Research está **confirmada** pelo post do próprio Google. A conclusão que importa confere: **depende da estrutura da tarefa**. Detalhes e as demais fontes sobre orquestração em [[validacao-de-orquestrador-de-agentes]].

## 🧠 6. Custo por tarefa aprovada (e orquestração adaptativa)

**Vale e é a melhor ideia dos relatórios:** custo total de **todas** as tentativas ÷ número de entregas **aprovadas** (por teste ou critério fixado antes). Os exemplos hipotéticos conferem na conta (US$ 0,40 a 60% e US$ 0,60 a 90% dão os mesmos US$ 0,667 por sucesso; US$ 0,50 a 70% × 90% dão US$ 0,714 × US$ 0,556). Se nada foi aprovado, o custo por aprovação não existe: registre como falha.

**"Orquestração adaptativa"** (agente único para tarefa simples, delegação só quando dividir compensa) é a hipótese certa, e o relatório a marca como [PROVÁVEL]. É o que o [[orquestradores-de-agentes]] já recomenda na prática ("uma sessão para tarefa simples").

**Exagerado para o seu estágio:**

- Benchmark de 30 tarefas × 4 arquiteturas × 3 repetições = **360 execuções**. Para uma pessoa, comece com 5 a 10 tarefas reais do Encaixe ou do vault, agente único × agente com validador determinístico.
- "Orquestrador SaaS", "5× receita, 3× menos custo": hipótese comercial sem dado (o próprio relatório admite que a promessa "não foi demonstrada").
- Os relatórios recomendam DeepEval e Ragas (Python) para "o orquestrador". O **Orquestra é Electron/TypeScript**, roda Claude Code via `@anthropic-ai/claude-agent-sdk` e outros agentes via ACP, com **assinatura** (janelas de uso de 5 h e semanal, ver `docs/reserva-de-uso.md` do projeto). A unidade de custo hoje é "% da janela", não dólar. O Agent SDK exporta tokens, custo estimado e traces por OpenTelemetry, que é por onde a medição começaria.

## 🧠 7. Loop de verificação

**Já coberto no vault, sem ficha nova:** os cenários observáveis estão em [[prompt-com-cenarios-de-verificacao]] (adotar); reproduzir → corrigir → provar está em [[correcao-de-bug-com-agentes]]; subir o app e provar é o `verify-<app>` do [[pstack-verificacao]] e o `/verify` nativo; "não declarar pronto sem evidência" é `principle-prove-it-works`.

**O que os relatórios acrescentam e vale anotar aqui:**

1. **Verificador determinístico primeiro** (schema, build, tipo, teste, Playwright), juiz LLM só no que código não verifica. Autocorreção só com o modelo relendo a própria resposta pode piorar o resultado.
2. **Política de parada fora do modelo:** máximo de tentativas (3 ou 4), tempo e orçamento; parar quando o mesmo erro se repete ou não há progresso; só tentar de novo com **evidência nova**; ao esgotar, marcar **bloqueada**, nunca "aprovada".
3. **Proteger o teste:** o implementador não pode alterar o teste que o avalia (`allow_test_modification: false` no exemplo do relatório, que é ilustrativo, não API).

## 🧠 8. Recursos do Claude Code citados: existem?

Conferido na documentação oficial (code.claude.com, 2026-11-26):

| Recurso | Existe? | O que a doc diz (resumo) | Correção ao relatório |
| --- | --- | --- | --- |
| `/goal [condição]` | Sim | Depois de cada turno, **outro modelo** verifica a condição; para quando vale, quando é impossível ou num erro seu. O avaliador **não roda comandos nem lê arquivos**: julga pelo que apareceu na conversa. Uma meta por sessão. | Confere. Escreva a condição como algo que a saída prova ("testes em X passam"). |
| `/loop [intervalo] [prompt]` | Sim (skill embutida) | Repete um prompt enquanto a sessão está aberta; intervalo mínimo 1 min, ou Claude escolhe o ritmo; tarefa recorrente **expira em 30 dias** (antes da v2.1.330, 7 dias). | Confere "monitorar CI ou processo temporário". |
| `/schedule` | Sim | Tarefas agendadas **na nuvem** (antes chamadas routines; alias `/routines`), intervalo mínimo 1 h. Para arquivo local, existem as tarefas agendadas do app desktop. | Confere. |
| `/run`, `/verify`, `/run-skill-generator` | Sim (skills embutidas) | `/run` sobe e usa o app; `/verify` confirma a mudança no app rodando, não só em teste; `/run-skill-generator` escreve a skill por projeto que ensina os dois a subir o app do zero. | Confere. É a versão nativa do `verify-<app>` do pstack: os dois fazem o mesmo; escolha um por projeto. |
| Hooks (`PreToolUse`, `PostToolUse`, `SessionStart`, `Stop`) | Sim | No `Stop`, **exit code 2 bloqueia a parada** e o stderr volta ao Claude como motivo; o campo `stop_hook_active` indica que já está continuando por causa de um hook. | Confere. |
| Subagents, Agent SDK, MCP | Sim | — | O Orquestra **já usa** o Agent SDK; "testar com adaptador" está feito. |
| CLI headless | Sim | `claude -p … --output-format json --max-turns N --max-budget-usd X`. O teto de gasto é **estimativa do cliente**, pode diferir da fatura, só vale em modo print, e inclui subagentes. | Confere, inclusive o aviso de que o teto pode ser ultrapassado. |
| Não citado | — | `claude plugin eval` (v2.1.269+) roda casos com graders contra um plugin ou skill, compara com baseline sem o plugin e faz gate no CI. | É a ferramenta de eval mais direta para as **skills do vault**, antes de qualquer Promptfoo. |

## ⚠️ 9. Problemas gerais dos relatórios

- **Selo [VERIFICADO] sem verificação:** os três dizem que consolidam pesquisa anterior "sem nova verificação de links". Mesmo assim, os números conferidos acima estavam quase todos certos; os erros são de **atualidade** (prefill, AutoGen arquivado, Ragas mudou de organização, Promptfoo e Langfuse foram comprados) e de **aplicação** ao seu contexto.
- **"O orquestrador" sem ler o código:** recomendam Python, LangGraph e Langfuse para um app TypeScript que roda por assinatura.
- **Prioridade "Alta" em quase tudo:** 10 de 12 linhas da tabela final de um relatório são "Alta". Prioridade que não ordena não serve; o radar decide pela dor existente.
- **Sobreposição de skills de design:** recomendam Impeccable + Emil + Taste "em etapas distintas", e as duas anti-slop disputam o mesmo gatilho (ver [[taste-skill]]).

## ✅ Como aplicar

1. Ao escrever prompt de produto: estável em cima, dinâmico embaixo; documento longo no topo; sem prefill; saída em `output_config.format` + validação Zod.
2. Antes de mudar arquitetura de agentes no Orquestra: medir 5 a 10 tarefas reais com custo por tarefa aprovada (janela de uso e tokens do Agent SDK via OTel).
3. Para skills do vault: `claude plugin eval` ou as evals do skill-creator antes de qualquer ferramenta externa.
4. Loop: `/goal` com condição verificável, ou Stop hook com script; sempre com limite e em worktree.

## 🔗 Ver também

- [[prompt-engineering]] · [[prompt-com-cenarios-de-verificacao]] · [[correcao-de-bug-com-agentes]] · [[pstack-verificacao]] · [[orquestradores-de-agentes]]
- [[promptfoo]] · [[langfuse]] · [[adr-001-observabilidade]]
- [[validacao-de-orquestrador-de-agentes]] (Smart Zone, multiagente, protocolo de teste T01–T20) · [[benchmarks-e-harness-de-agentes]]
- Skill [prompt-engineering-agente](../../agentes/skills/prompt-engineering-agente/SKILL.md)

## 📚 Fontes

- [Prompting 101 | Code w/ Claude](https://www.youtube.com/watch?v=ysPbXH0LpIE): título, canal, data e palestrantes via oEmbed e descrição da página (lidos em 2026-11-26)
- [anthropics/prompt-eng-interactive-tutorial — 09 Complex Prompts from Scratch](https://github.com/anthropics/prompt-eng-interactive-tutorial) (lido em 2026-11-26)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): prefill, 3–5 exemplos, dados longos no topo (lido em 2026-11-26)
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (29/09/2025)
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) e [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) (lidos em 2026-11-26)
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) (13/06/2025, lido em 2026-11-26)
- [arXiv 2512.08296 — Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (resumo via API do arXiv, 2026-11-26)
- Claude Code: [commands](https://code.claude.com/docs/en/commands), [goal](https://code.claude.com/docs/en/goal), [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks), [skills — Run and verify your app](https://code.claude.com/docs/en/skills), [hooks](https://code.claude.com/docs/en/hooks), [cli-reference](https://code.claude.com/docs/en/cli-reference), [memory](https://code.claude.com/docs/en/memory), [best-practices](https://code.claude.com/docs/en/best-practices), [plugin-evals](https://code.claude.com/docs/en/plugin-evals), [agent-sdk/observability](https://code.claude.com/docs/en/agent-sdk/observability) (lidos em 2026-11-26)
- `~/Projetos/orquestra/README.md`, `package.json` e `docs/reserva-de-uso.md` (lidos em 2026-11-26)
- Relatórios "Engenharia de prompts, contexto e agentes de IA", "Ferramentas e arquitetura de agentes de IA" e "Agentes de IA, automação e loops de verificação" (2026-11-26)
