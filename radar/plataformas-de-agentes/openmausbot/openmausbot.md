---
titulo: "OpenMausBot — time de bots num app de chat, rodando seus Claude Code, Codex, Grok e Cursor"
resumo: "App desktop Apache-2.0 em que cada bot é um agente de verdade (claude, codex, grok ou cursor-agent no seu CLI), com canal, pasta de trabalho, apps conectados e rotinas; faz código (devolve branch e PR), suporte e rotina. Testar como a camada de bots assíncrona, no lugar do Grok Bot e com o nível de aprovação trocado de Full access para Ask."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, bots, open-source]
status: ativo
atualizado: 2026-11-19
# radar (lido por gerar-indices.py e por agentes)
radar: testar
categoria: plataformas-de-agentes
natureza: ferramenta
quando_usar: "Delegar pelo chat ou pelo celular, sem estar no Mac: ajuste de código que volta como PR, rascunho de resposta de suporte, rotina agendada (métricas, resumo, triagem), pedido ao 05-Editor que roda no seu Claude Code com AGENTS.md e skills."
quando_nao_usar: "Ao lado do Grok Bot (são concorrentes); com o nível padrão Full access; 'This computer' num Mac logado em banco ou produção; resposta de suporte enviada sem você revisar; trabalho que você está revisando ao vivo (aí é o Maestri)."
pre_requisito: "claude ou codex instalado e logado; nível de aprovação trocado para Ask ou Approve for me; Mac ligado (ou MausBot Cloud, Boat ou VPS próprio) para o bot trabalhar com você fora."
---

# OpenMausBot

> **Radar: 🧪 testar.** É a camada de **bots assíncronos**: você manda no chat (ou no celular) e o bot trabalha sozinho, em código, suporte ou rotina. Concorre com o [[grok-bot]], então teste um dos dois, não os dois. Para o seu caso ele encaixa melhor, porque roda o **seu** Claude Code nos seus arquivos locais. [PROVÁVEL] Como é o CLI `claude` sem modificação, ele deve ler o `AGENTS.md`/`CLAUDE.md` do projeto e as suas skills. Confirme no primeiro teste.

## O que é

- Repositório [`milind-soni/OpenMausBot`](https://github.com/milind-soni/OpenMausBot), **Apache-2.0** (exceto a pasta `enterprise/`), criado em 2026-08-11 como alternativa aberta ao [[grok-bot]].
- Números de 2026-11-19 (API do GitHub): ~25,7 mil estrelas (eram ~22,9 mil em 2026-11-15), ~282 contribuidores em 2026-11-15, release `v0.1.171` de 2026-11-19. O autor fez ~6,1 mil commits e o segundo, ~780: é **projeto de um mantenedor principal**, ainda em `0.x`, com release quase diária.
- Arquitetura: um app Electron (macOS, Windows, Ubuntu; app de celular pareado) e um *harness* local em `127.0.0.1:8799` que roda os CLIs `claude`, `codex`, `grok` e `cursor-agent` com as **suas** assinaturas, sem proxy no meio. Transcrições, chaves e eventos ficam em `~/.openmausbot`.
- Cada bot tem modelo, personalidade, memória e skills. Os **canais** (Trabalho, Pessoal, um por projeto) têm transcrição, instruções compartilhadas, **pasta de trabalho** e lista de bots próprias.

## Faz código? Sim

- O bot é um Claude Code, Codex, Grok Build ou Cursor Agent rodando de verdade, numa pasta de trabalho. Lê e edita arquivos e roda comandos, passando pelo nível de aprovação.
- Pasta que é repositório do GitHub, emprestada à MausBot Cloud: os bots **devolvem a mudança como branch e pull request** (pela conexão do GitHub) quando o Mac está desligado.
- Tem servidor MCP e CLI `openmausbot` para dirigir os bots de fora (outro agente, script, CI). Esse acesso não expõe aprovações nem credenciais.

## Nível de aprovação: o ponto mais importante

- **Todo bot e conversa nasce em Full access**, o modo mais permissivo de cada motor. Isso inclui bots importados de team pronto. Full access liga na hora, sem confirmação.
- Níveis: **Ask for approval** (pede para comando e edição), **Auto-accept edits**, **Approve for me** (revisão automática do provedor, pergunta o resto) e **Full access**.
- O bot lê os próprios arquivos (memória, skills, `SOUL.md`) sem pedir, em qualquer nível.
- **Triggers** (agendamento e webhook) o bot cria **sem pedir confirmação**. Aparece um cartão com Editar, Pausar e Desfazer.

## Como encaixa em cada frente

| Frente | Uso que vale | Cuidado |
| --- | --- | --- |
| **Código** | Do celular: "corrige o bug X no Encaixe e abre PR". Bot com Claude Code na pasta do repositório, nível Ask ou Approve for me | O PR passa pela mesma revisão de sempre ([[correcao-de-bug-com-agentes]]). Nada de merge pelo bot |
| **Vídeo (05-Editor)** | Bot com Claude Code na pasta `05-Editor`: ele lê o `AGENTS.md` e segue os guias ("edita o lote v3 como POV e me mostra o storyboard") | Mídia fica no SSD e fora do git: precisa do **Mac ligado**. A cópia na nuvem para em 3 GB e pula pastas grandes |
| **Suporte** | Gmail ou Slack conectado via Composio: triagem e **rascunho** de resposta, com você enviando | Nunca envio automático. Dados de cliente passam pelo Composio (mais um operador sob LGPD) |
| **Rotina** | Trigger semanal: métricas D+1/D+7, resumo de inbox, pesquisa de concorrentes | Revise cada trigger que o bot criar |

## Quando usar

- Quando você **não está no Mac** ou não quer acompanhar: manda pelo chat e recebe o resultado (PR, rascunho, relatório).
- Para tarefas que repetem toda semana e cabem num bot dono delas.

## Quando não usar

- Ao lado do [[grok-bot]]: dois times de bots para o mesmo trabalho só duplicam memória e custo. Escolha um.
- Para trabalho que você está revisando ao vivo, com vários agentes conversando: isso é o [[maestri]].
- Em Full access, ou com "This computer" num Mac logado em banco, e-mail pessoal e produção: um prompt injection vindo de um e-mail lido pelo bot alcança tudo o que o Mac alcança.

## Como usar bem

1. Instale o app e, **antes do primeiro bot**, troque o nível para **Ask for approval** (ou Approve for me em bot de código).
2. Comece com **dois bots**: "Dev", com Claude Code no canal de um repositório, e "Editor", com Claude Code na pasta `05-Editor`. Instrução curta; o resto vem do `AGENTS.md` do projeto.
3. Prove o fluxo com uma tarefa pequena de cada: um ajuste que volta como PR e um storyboard de vídeo.
4. Conecte apps um por vez e só quando houver rotina. Para suporte, Gmail com rascunho.
5. Team importado (BotMRR ou `openmausbot-teams`): leia o Markdown inteiro antes, como qualquer instrução de terceiro.
6. Desligue a analytics em Settings → General → Usage analytics se não quiser enviar uso ao PostHog. [INCERTO] Não está claro se ela vem ligada por padrão.
7. Quando ficar bom, fixe a versão: é `0.x` com release diária.

## Riscos e custos

- **Custo:** grátis no modo local, usando as assinaturas que você já paga. MausBot Cloud, Boat (computador na nuvem) e vozes hospedadas são pagos. [INCERTO] Preços não conferidos.
- **Superfície de ataque:** bot com computador, apps conectados e trigger automático é o cenário de maior risco de prompt injection.
- **Dependência** de um mantenedor e de serviços patrocinadores (Boat, ModelGo) no caminho padrão.
- **Golpe com o nome:** o README avisa que nenhum token cripto com o nome OpenMausBot, Maus ou SupaMaus é do projeto.

## Ver também

- [[orquestradores-de-agentes]] · [[grok-bot]] · [[maestri]] · [[bots-donos-de-feature]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- Reel de @igao.ia (instagram.com/reel/DfyQxjBPL9V), lido em 2026-11-19: confirma o mesmo projeto (computador por bot, memória, integrações, tarefas agendadas, vários bots). Não traz informação nova sobre aprovação ou custo.
- [README](https://github.com/milind-soni/OpenMausBot) e docs do repositório (`approval-levels.md`, `files.md`, `cursor.md`, `analytics.md`), mais a API do GitHub para licença, estrelas, contribuidores e release. Lidos em 2026-11-15.
