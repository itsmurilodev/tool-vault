---
titulo: "Orquestradores de agentes — Maestri, OpenMausBot, Grok Bot, Orca e qual usar em cada frente"
resumo: "Os orquestradores se dividem pelo modo de trabalho, não pelo tipo de tarefa: nativo do Claude Code, mesa de trabalho síncrona no Mac (Maestri, Orca, Conductor, Paradev) e bots assíncronos pelo chat (OpenMausBot, Grok Bot, OpenBot, OpenClaw), que também fazem código. Guia por frente: código, vídeo, suporte e rotina."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, comparacao, produtividade]
status: ativo
atualizado: 2026-11-15
---

# Orquestradores de agentes

## 📌 Resumo

Os bots (OpenMausBot, Grok Bot) **também fazem código**. Por isso a divisão certa é pelo **modo de trabalho**, não pelo tipo de tarefa:

1. **Nativo do Claude Code:** subagents, agent teams e sessões paralelas em worktree. Você já tem.
2. **Mesa de trabalho (síncrono):** você está no Mac, vendo vários agentes ao mesmo tempo, revisando diff e respondendo na hora. [[maestri]] (instalado), [[orca]], Conductor, Paradev, Claude Squad. **Escolha um.**
3. **Bots (assíncrono):** você manda pelo chat ou pelo celular e recebe o resultado depois: um PR, um rascunho, um relatório. Serve para código, suporte, vídeo e rotina. [[openmausbot]], [[grok-bot]], OpenClaw. **Escolha um.**

As camadas 2 e 3 **se somam**: uma é para quando você está trabalhando junto, a outra para quando delega e sai. O que não se soma são duas ferramentas da mesma camada.

> 💡 **Analogia:** a camada 2 é a sua bancada, com os ajudantes trabalhando na sua frente. A camada 3 é mandar mensagem para a equipe: "resolve isso e me avisa". Os dois servem para qualquer tipo de serviço; o que muda é se você está presente.

## 🗺️ As três camadas

```mermaid
flowchart TD
    subgraph N["1. Nativo (já tem)"]
        SA["Subagents"]
        WS["Sessões em worktree<br/>no app do Claude Code"]
        AT["Agent teams<br/>(experimental)"]
    end
    subgraph C["2. Mesa de trabalho — você presente (escolha 1)"]
        MA["Maestri 🧪"]
        OR["Orca ⏳"]
    end
    subgraph B["3. Bots — você delega e sai (escolha 1)"]
        OM["OpenMausBot 🧪"]
        GB["Grok Bot ⏳"]
    end
    N --> C
    N --> B
```

## 🧭 Por frente de trabalho

| Frente | Você no Mac, acompanhando | Delegando pelo chat ou celular |
| --- | --- | --- |
| **Código** | **Maestri:** implementador + revisor; experimento num floor com branch. Tarefa simples: uma sessão do Claude Code | **OpenMausBot:** bot "Dev" com Claude Code na pasta do repo, nível Ask, devolve PR. Mac desligado: Grok Bot (Cloud Agents da Cursor) |
| **Vídeo (05-Editor)** | **Maestri:** um agente edita seguindo o `AGENTS.md`, outro roda o guia de qualidade no export; portal para revisar | **OpenMausBot** com o Mac ligado: "edita o lote v3 como POV e me mostra o storyboard". O Grok Bot não alcança a mídia no SSD |
| **Suporte** | Claude Code com o conector de e-mail, você revisando cada resposta | **OpenMausBot:** Gmail ou Slack via Composio, o bot faz triagem e **rascunho**, você envia. Para o inbox do produto (AsyncHub), ver [[chatwoot]] |
| **Rotina** (métricas, resumo, pesquisa) | — | **OpenMausBot:** trigger semanal num bot dono da rotina; ou routines do Maestri, se a rotina for do projeto aberto no canvas |

**Regra de bolso:** o gargalo é a sua revisão. Até 3 agentes de código ativos ao mesmo tempo; tudo que volta do bot como PR ou rascunho passa por você antes de ir para o mundo.

## 📋 Comparação

### Camada 2 — mesa de trabalho

| | [[maestri]] | [[orca]] | Conductor | Paradev (ex-Superset) | Claude Squad |
| --- | --- | --- | --- | --- | --- |
| Radar | 🧪 testar | ⏳ avaliar | sem ficha | sem ficha | sem ficha |
| Forma | Canvas infinito | IDE com abas e splits | App de workspaces | App de workspaces | TUI no terminal |
| Plataforma | macOS (Apple Silicon) | macOS, Windows, Linux | macOS | macOS; Linux experimental | Terminal (tmux) |
| Licença | Proprietária | MIT | Não informada | MIT | AGPL-3.0 |
| Preço | Free (1 workspace) · Pro US$ 18 uma vez | Grátis | Não encontrado | Grátis; automações no Pro | Grátis |
| Agente coordena outros | Sim (`maestri ask`, bands) | Sim (coordenador + workers, experimental) | Não informado | Não informado | Não |

### Camada 3 — bots

| | [[openmausbot]] | [[grok-bot]] | OpenClaw |
| --- | --- | --- | --- |
| Radar | 🧪 testar | ⏳ avaliar | sem ficha |
| Motor | Seus CLIs: Claude Code, Codex, Grok, Cursor | Grok + Cloud Agents da Cursor | Plugável (Claude, Codex, local) |
| Faz código | Sim, na pasta de trabalho; devolve branch e PR | Sim, delegando aos Cloud Agents | [INCERTO] não avaliado |
| Computador | Um por bot: seu Mac, VM local ou nuvem paga | Um só, compartilhado por todos os bots | O seu |
| Roda com o Mac desligado | Só com MausBot Cloud, Boat ou VPS | Sim | Não avaliado |
| Licença e custo | Apache-2.0; grátis local | Proprietário; plano Cursor ou SuperGrok | MIT |
| Ponto de atenção | Nasce em **Full access**: troque para Ask | Apps e logins valem para todos os bots | Instalação `curl \| bash`; segurança não avaliada |

### Camada 1 — nativo do Claude Code

| Recurso | O que faz | Quando usar |
| --- | --- | --- |
| Subagents | Delega com contexto próprio; só o resumo volta | Pesquisa, exploração, revisão focada |
| Sessões paralelas em worktree | O app desktop abre cada sessão na própria worktree | 1 a 3 tarefas independentes, cada uma com seu PR |
| Agent teams | Líder + colegas que conversam. **Experimental** (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`), bem mais caro em token | Discussão entre agentes sem sair do Claude Code |

## 🧭 Como decidir

```mermaid
flowchart TD
    Q0{"Você vai acompanhar<br/>enquanto roda?"} -- "sim" --> Q1{"Quantos agentes?"}
    Q1 -- "1" --> S["Sessão do Claude Code<br/>+ subagents"]
    Q1 -- "2-3 independentes" --> W["Sessões em worktree"]
    Q1 -- "papéis que conversam" --> M["Maestri"]
    Q0 -- "não: mando e saio" --> Q2{"Depende de arquivo<br/>no Mac (SSD, mídia)?"}
    Q2 -- "sim" --> OM["OpenMausBot<br/>com Mac ligado"]
    Q2 -- "não" --> Q3{"Precisa rodar com<br/>o Mac desligado?"}
    Q3 -- "não" --> OM
    Q3 -- "sim" --> GB["Grok Bot<br/>ou MausBot Cloud"]
```

## ⚠️ Os outros, sem ficha (pesquisa rápida)

- **Conductor** (conductor.build): app só para Mac com Claude Code, Codex, Cursor e OpenCode em workspaces isolados. A página não mostra preço, empresa nem licença. Mesmo papel do Maestri.
- **Paradev** (ex-Superset, `superset-sh/superset`, MIT, ~16 mil estrelas): worktree por tarefa, revisão e PR no app; automações e acesso remoto no Pro. Mesmo papel do Maestri.
- **Claude Squad** (`smtg-ai/claude-squad`, AGPL-3.0, ~8,8 mil estrelas): TUI com tmux e worktree, a opção mais leve.
- **Vibe Kanban** (`BloopAI/vibe-kanban`): **anunciou encerramento**. Não adote.
- **OpenBot** — dois projetos com o mesmo nome:
  - [[openbot-nightly]] (openbot.run, ⛔ evitar): concorre direto com o OpenMausBot e roda 12 CLIs (Codex, Claude Code, Grok, Cursor…), mas todo agente fica em acesso total sem confirmação, e a licença PolyForm Noncommercial cobra pelo uso da Async.
  - [[openbot-copilotkit]] (open.bot, ⏳ avaliar): template MIT de "colegas de IA" com política, aprovação e auditoria para empresas, que usa chave de API. Serve para projeto de cliente, não para a sua produtividade.
- **OpenClaw** (`openclaw/openclaw`, MIT, ~394 mil estrelas): assistente que responde em WhatsApp, Telegram, Slack e outros. Concorre com o OpenMausBot. Segurança e permissões não avaliadas.

## ✅ Como aplicar agora

1. **Mesa de trabalho:** teste o Maestri num projeto real com implementador + revisor (passo a passo em [[maestri]]).
2. **Bots:** teste o OpenMausBot com dois bots, "Dev" (repo do Encaixe ou do site) e "Editor" (pasta `05-Editor`), nível **Ask**. Compare com o que você já fazia no Grok Bot.
3. Depois de 2 semanas, fique com **um** de cada camada e registre o porquê na ficha (vira `adotar` ou cai).
4. Não instale Orca, Conductor, Paradev, Claude Squad, OpenBot nem OpenClaw durante o teste.

## 🔗 Ver também

- [[agentes-em-nuvem-vs-worktrees]] · [[claude-code-na-nuvem]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes (lidas em 2026-11-15)

- Maestri: [site](https://www.themaestri.app/en), [docs](https://www.themaestri.app/en/docs), [termos](https://www.themaestri.app/en/terms).
- OpenMausBot: [README e docs](https://github.com/milind-soni/OpenMausBot) (`approval-levels.md`, `files.md`, `cursor.md`).
- OpenBot: [nightly-labs/openbot](https://github.com/nightly-labs/openbot), [openbot.run/pricing](https://openbot.run/pricing), [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot), [open.bot/pricing](https://open.bot/pricing).
- Grok Bot: [docs da xAI](https://docs.x.ai/grok-bot/overview).
- Orca: [stablyai/orca](https://github.com/stablyai/orca), [docs](https://orca.dev/docs/cli/orchestration).
- Conductor: [conductor.build](https://www.conductor.build). Paradev: [superset-sh/superset](https://github.com/superset-sh/superset). Claude Squad: [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad). Vibe Kanban: [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban). OpenClaw: [openclaw/openclaw](https://github.com/openclaw/openclaw).
- Claude Code: [agent teams](https://code.claude.com/docs/en/agent-teams), [subagents](https://code.claude.com/docs/en/sub-agents).
