---
titulo: "Agentes Chat (agentes.chat) — chat de equipe tipo Slack em que agentes são membros do workspace"
resumo: "Plataforma AGPL-3.0 (com licença comercial dupla) da AGENTESCHAT, LLC: canais e DMs com pessoas e agentes, aprovação de ações sensíveis, orçamento por agente, rotinas, memória e importação do OpenMausBot e do OpenBot. Criada em 2026-11-09, com releases diárias. Concorre com o OpenMausBot, que está em teste. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, bots, orquestracao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Gatilho para TESTAR: o teste do OpenMausBot falhar por falta de canal compartilhado, aprovação no chat ou orçamento por agente, ou a Async passar a ter 2+ pessoas (sócio, freelancer, cliente) que precisam falar com os mesmos agentes no mesmo canal. Sem instalar, serve hoje como referência de arquitetura (docs/adr) para o orquestrador próprio."
quando_nao_usar: "Ao lado do OpenMausBot (mesma camada de bots: escolha um); em produção ou com credencial real antes de semanas sem release diária; no Mac de trabalho como 'computador do agente'; para revender com marca própria ou fechar o código sem a licença comercial."
pre_requisito: "Servidor Linux isolado (2 vCPU e 4 GB como ponto de partida, sem medição oficial), conta Tailscale, chave de modelo própria, TELEMETRY=off no .env e uma tarefa real para comparar com o OpenMausBot."
---

# Agentes Chat (agentes.chat)

> **Radar: ⏳ avaliar.** Bem desenhado no papel (aprovação, orçamento, permissões por agente), mas tem 17 dias de vida e concorre de frente com o [[openmausbot]], que já está em teste. Entra só se o OpenMausBot falhar no que o Agentes Chat promete resolver.

## O que é

**Identificação do projeto.** O nome do relatório é genérico, mas a descrição dele (chat tipo Slack, aprovações, orçamentos, importação do OpenBot.run em beta, planos Personal US$ 29, Team US$ 49 e Business US$ 99) bate com o `agentes-chat/agentes-chat` (site agentes.chat), da AGENTESCHAT, LLC (Wilmington, Delaware, EUA). A identificação é segura: README, site e preços conferem item a item.

Dados via `gh api` em 2026-11-26:

- Criado em **2026-11-09**: 2.066 estrelas, 419 forks, ~45 contribuidores (contando bots e o próprio `claude`), 456 issues/PRs abertos, push no mesmo dia.
- 39 releases em 17 dias: v0.1.17 em 2026-11-26, três releases nas últimas 24 h, app desktop em `desktop-v0.8.18`. Instável por construção.
- 229 ADRs em `docs/adr`. Para quem quer estudar arquitetura de orquestrador, esse é o material útil.
- Stack: Bun, Hono, Drizzle e PostgreSQL (com pgvector) no servidor; React, Vite e TanStack na web; Expo no celular; Tauri no desktop.

**O que faz (README, afirmações do fornecedor):** canais, threads e DMs com pessoas e agentes; cada agente tem papel, dono, modelo (Claude, OpenAI, Gemini, DeepSeek, Kimi, Z.ai, MiniMax, OpenRouter) e orçamento mensal checado antes de cada chamada. Um roteador escolhe até quatro agentes para mensagens sem menção e "nunca concede permissão". Merge, deploy, rollback e o que um conector marcar como sensível esperam aprovação do dono num cartão no chat. Tem conectores MCP com escopo por agente, skills `SKILL.md`, rotinas por horário ou evento (PR do GitHub, issue do Sentry, e-mail), memória, wiki com `[[links]]` e importação do Obsidian, Drive e quadro de tarefas. Agentes rodam comandos num "computador" (por padrão o próprio servidor) e podem pensar com o Claude Code ou o Codex do plano logado nessa máquina (Codex "ainda em teste"). Interface em 14 idiomas, inclusive pt-BR.

**Importação (beta):** traz agentes, skills, canais, rotinas e memória de Grok Bot, ChatGPT dots, OpenBot.run, OpenMausBot, Hermes Agent, OpenClaw e Paperclip; as chaves nunca vêm junto.

**Licença (lida em `COMMERCIAL.md` e `NOTICE`):** AGPL-3.0-only, com duas exigências extras do `NOTICE`: manter a atribuição "Based on agentes.chat by AGENTESCHAT, LLC" na tela Sobre, e permissão para publicar os apps em lojas. Rodar no próprio servidor, usar na empresa com quantas pessoas quiser e instalar para cliente cobrando pelo serviço é permitido sem pagar. Licença comercial (por contrato) só para quem altera e oferece a terceiros sem publicar o código, revende com marca própria sem atribuição ou embute num produto fechado. Contribuições entram sob CLA. Nome e logo são marca registrada (`TRADEMARKS.md`).

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Plataforma colaborativa tipo Slack, agentes com memória, habilidades, tarefas por horário e evento, aprovações, permissões, orçamento | ✅ | README |
| Integra Claude, Codex, Gemini; importa agentes, OpenBot.run em beta | ✅ (Codex "ainda em teste"; importação inteira é beta) | README |
| Docker Compose, PostgreSQL, MCP, navegador, ambiente computacional | ✅ (Postgres com pgvector; navegador em beta via `agent-browser`) | README, `SELF_HOSTING.md` |
| AGPL-3.0, self-host gratuito | ✅, mas o relatório omite o `NOTICE` (atribuição obrigatória), a licença comercial dupla e o CLA | `COMMERCIAL.md` |
| Cloud: Personal US$ 29, Team US$ 49, Business US$ 99/mês; anual US$ 24, 40, 82 | ✅ (Team até 10 pessoas e Business até 25, extras a US$ 4/pessoa/mês) | agentes.chat, lido em 2026-11-26 |
| "Projeto recente e ativo; histórico de estabilidade limitado" | ✅, e mais forte do que o relatório diz: 17 dias e 39 releases | `gh api` |
| Não citado pelo relatório | Telemetria ligada por padrão no self-host (relatório diário de uso para `telemetry.agentes.chat`); desliga com `TELEMETRY=off` | `.env.example`, `apps/server/src/telemetry.ts` |

## Quando usar

- **Como leitura, sem instalar:** os ADRs de roteador, aprovação, orçamento e permissão por conector são referência para o orquestrador próprio.
- **Teste, só com gatilho:** se o OpenMausBot não der conta de canal compartilhado com outra pessoa, aprovação no chat ou teto de gasto por agente. O teste é num VPS isolado, com uma tarefa real e o mesmo modelo dos dois lados, medindo custo por tarefa aceita.

## Quando não usar

- **Ao lado do OpenMausBot.** É a camada 3 de [[orquestradores-de-agentes]] (bots assíncronos): escolha um.
- **Em produção, ou com credenciais de cliente,** enquanto houver release diária.
- **No Mac de trabalho como computador do agente.** O padrão é o agente rodar comandos no próprio servidor; o app desktop oferece usar o Mac ("depois de perguntar").
- O navegador do agente usa o `agent-browser`, que está em ⛔ evitar no radar ([[agent-browser]]).

## Como usar

1. Hoje: ler `docs/adr` e `SELF_HOSTING.md` no GitHub. Não instalar.
2. Se o gatilho aparecer: VPS descartável e **sem** `curl -fsSL https://agentes.chat/install | sh` direto. Ler o script antes, porque ele instala Docker e liga a máquina na sua tailnet do Tailscale. Fixar a versão (tag), pôr `TELEMETRY=off` no `.env` e usar chave de modelo com limite de gasto.
3. Importar um agente do OpenMausBot e comparar a mesma tarefa nos dois.

## Riscos e custos

- **Maturidade:** 17 dias, release diária, desktop sem notarização no Mac e instalador do Windows sem assinatura (README).
- **Superfície de ataque:** agente com computador, navegador, caixa de e-mail (beta, envio pede aprovação por padrão) e conector Postgres só leitura (beta). O roteador usa um modelo pequeno ("Jev") na sua chave.
- **Telemetria ligada por padrão** no self-host: só contagens, segundo o `.env.example`, mas sai da máquina até você desligar.
- **Custo:** self-host grátis, mais o VPS e os modelos. Cloud a partir de US$ 24/mês (anual).
- **Licença:** AGPL-3.0 com atribuição obrigatória. Para entregar a um cliente basta manter a atribuição e publicar as alterações; white-label fechado exige contrato.
- **Dependência de uma empresa nova:** CLA permite à AGENTESCHAT relicenciar contribuições.

## Ver também

- [[openmausbot]] · [[openbot-nightly]] · [[grok-bot]] · [[orquestradores-de-agentes]] · [[agent-browser]]
- [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat): README, `COMMERCIAL.md`, `SELF_HOSTING.md`, `.env.example`, `apps/server/src/telemetry.ts`, releases, `docs/adr` (lidos via `gh api` em 2026-11-26)
- [agentes.chat](https://agentes.chat): planos e preços (lido em 2026-11-26)
- [AlphaSignal, 2026-11-15](https://alphasignal.ai/news/agentes-chat-turns-team-chat-into-an-open-source-ai-agent-control-plane): matéria secundária, usada só para confirmar a identificação
