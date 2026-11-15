---
titulo: "Orca — IDE open source para rodar frotas de agentes em worktrees (Stably AI)"
resumo: "App desktop MIT (macOS, Windows, Linux) que roda Claude Code, Codex e qualquer CLI de agente em paralelo, um por worktree, com coordenador que distribui tarefas a workers, diff, navegador, GitHub/Linear e app de celular. Concorre com o Maestri: avaliar só se ele não bastar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, worktree, open-source]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: ferramenta
quando_usar: "Se o Maestri não bastar: precisar de Windows/Linux, de código aberto, de tarefas puxadas do GitHub ou Linear para worktrees, de acompanhar e responder agentes pelo celular, ou de rodar workers em host SSH ou VM própria."
quando_nao_usar: "Junto com o Maestri (concorrente direto); 1 ou 2 tarefas (o app do Claude Code já dá worktree por sessão); orquestração (Experimental) em fluxo crítico; .env de produção copiado para worktree."
pre_requisito: "Agentes CLI instalados e logados; para orquestração, ativar em Settings → Experimental; telemetria desligada (DO_NOT_TRACK=1) se o projeto for de cliente."
---

# Orca

> **Radar: ⏳ avaliar.** Projeto sério e muito ativo, mas resolve o mesmo problema do [[maestri]], que já está instalado. Só entra se surgir um gatilho que o Maestri não cobre.

## O que é

- App desktop da **Stably AI**, repositório [`stablyai/orca`](https://github.com/stablyai/orca), **licença MIT**, criado em 2026-03-17.
- Números conferidos em 2026-11-15 via API do GitHub: ~125 mil estrelas, ~668 contribuidores, release `v1.4.259` de 2026-11-14 (lançamento quase diário). A proporção contribuidores/estrelas e o ritmo de release indicam projeto real, não estrela inflada.
- Não roda modelo: usa as suas assinaturas (Claude Code, Codex, OpenCode, Pi, qualquer CLI).
- O que oferece:
  - **Worktree por tarefa**, criada a partir de issue do GitHub, Linear, Jira ou MR do GitLab, com o nome do branch derivado dela.
  - **Orquestração (Experimental):** um agente coordenador cria um *run*, quebra em *tasks* e inicia *workers* em worktrees novas (`orca orchestration worker-start --agent claude|codex`). Workers reportam `worker_done` uma vez, fazem perguntas bloqueantes ao coordenador e podem abrir helpers até a profundidade 4.
  - **Revisão:** diff com nota em linha específica devolvida ao agente; rascunho de commit e PR; checks que falharam e comentários de review voltam para o agente corrigir.
  - **Onde roda:** local, host SSH, Orca Server remoto pareado ou VM por workspace (Vercel Sandbox, Fly, Modal, Docker) via receita `orca.yaml`. A Orca **não vende VM**: você paga o provedor.
  - **App de celular** (iOS e Android) para receber aviso quando um agente precisa de você e responder.
  - Automações agendadas, navegador com *design mode*, emulador mobile, computer use, ditado e painel de uso dos limites de cada conta.
- **Preço:** "free and open source". A página `/pricing` dá 404; existe uma página Enterprise que não foi lida. [INCERTO] Se algum recurso (contas, relay do celular) exige plano pago.
- **Telemetria ligada por padrão** nos builds empacotados, enviada ao PostHog nos EUA: versão, SO, IDs aleatórios, eventos de uso e contagem de tokens, sem prompt, código ou caminho. Desliga em Settings → Privacy, ou com `DO_NOT_TRACK=1` ou `ORCA_TELEMETRY_DISABLED=1`.

## Quando usar

- Precisar do mesmo fluxo em Windows ou Linux, ou exigir código aberto e auditável.
- Trabalho que nasce em issue do GitHub ou Linear e você quer uma worktree por issue com PR e checks no mesmo lugar.
- Tarefa grande que um coordenador pode quebrar em partes independentes, cada uma num worker com a própria worktree.
- Querer acompanhar e destravar agentes pelo celular, ou rodar workers numa máquina remota que fica ligada.

## Quando não usar

- Ao lado do [[maestri]]: os dois disputam o mesmo papel. Escolha um por projeto.
- Uma ou duas tarefas: as sessões do app desktop do Claude Code já criam worktree por sessão.
- Orquestração em fluxo crítico: está marcada como Experimental e comandos antigos foram aposentados sem aviso de compatibilidade.
- Workers em paralelo que precisam subir o app e o banco ao mesmo tempo na sua máquina: worktree não isola portas nem banco (ver [[agentes-em-nuvem-vs-worktrees]]).

## Como usar bem

1. Instale pelo nome completo: `brew install --cask stablyai/orca/orca` (o cask `orca` sozinho é outro programa, da Plotly).
2. Desligue a telemetria antes de abrir projeto de cliente.
3. Configure o que a worktree precisa sem copiar segredo à toa: `orca.yaml` com `worktree.sharedDirectories: [node_modules]` (vira symlink) e `.worktreeinclude` só com o `.env` de desenvolvimento (vira cópia real em cada worktree).
4. Comece por worktree por issue e revisão de diff. Ligue a orquestração só depois, com 2 ou 3 workers no máximo.
5. No coordenador, crie tarefas com especificação e cenário de verificação ([[prompt-com-cenarios-de-verificacao]]) e espere com `orca orchestration check --wait --types worker_done,escalation,question`.
6. Ligue as regras de limpeza de workspace só depois de entender que elas podem apagar a worktree em segundos.

## Riscos e custos

- **Telemetria por padrão** (ver acima). O IP chega ao PostHog mesmo sem nome ou e-mail.
- **Orca Server remoto:** quem tiver o link de pareamento conecta. Trate o link como senha.
- **Receita `orca.yaml` versionada** roda scripts de criação e destruição de VM: revise como código.
- **`.worktreeinclude`** multiplica o `.env` por worktree. Nunca coloque credencial de produção nele.
- Ritmo de release diário: ótimo para correção, ruim para estabilidade. Fixe a versão em projeto que importa.

## Ver também

- [[orquestradores-de-agentes]] · [[maestri]] · [[agentes-em-nuvem-vs-worktrees]] · [[portless]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [README de stablyai/orca](https://github.com/stablyai/orca) e API do GitHub (estrelas, contribuidores, releases) — 2026-11-15.
- Docs: [orquestração](https://orca.dev/docs/cli/orchestration), [worktrees](https://orca.dev/docs/model/worktrees), [onde rodar](https://orca.dev/docs/ways-to-run), [telemetria](https://orca.dev/docs/telemetry) — lidos em 2026-11-15.
