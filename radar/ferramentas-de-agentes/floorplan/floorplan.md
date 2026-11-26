---
titulo: "Floorplan — mapa interativo do app (partes, arquivos, endpoints, telas) desenhado pelo Claude ou Codex"
resumo: "Plugin MIT do Claude Code e do Codex (Hayden Smith, 1 mês de vida, ~6,9 mil estrelas) que gera um mapa navegável do app em linguagem simples, com Health check (chave no código, tabela Supabase sem RLS, endpoint aberto) e Recent work. Pré-1.0 e sem dor medida que o peça: avaliar, com gatilho no ERP Dias do Canto ou em codebase de cliente desconhecida."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, mapa-de-codigo, arquitetura]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: entender ou entregar a arquitetura de um app que você não escreveu ou não lembra (diagnóstico do ERP Dias do Canto, Laravel + React; codebase legada de cliente novo; onboarding de alguém no Encaixe ou no AsyncHub), quando ler o código e perguntar ao agente já custou horas. Aí testar numa cópia, conferindo rotas e dependências conhecidas."
quando_nao_usar: "No Orquestra, onde o Graphify já é o mapa combinado no AGENTS.md (não somar dois mapas no mesmo repo); como auditoria de segurança (o Health check é triagem; o padrão é o Semgrep); em projeto pequeno que o agente navega com busca; como dependência crítica do orquestrador (pré-1.0, release quase diária, sem API estável)."
pre_requisito: "Node.js 18+, Claude Code ou Codex logado, uma cópia do repositório sem .env nem credencial de produção, e uma lista de rotas e dependências conhecidas para conferir o mapa."
---

# Floorplan

> **Radar: ⏳ avaliar.** Bom para *ver* um app (partes, telas, endpoints, serviços externos) e triar riscos óbvios, mas tem um mês de vida e nenhum projeto seu pede isso hoje. Se o gatilho aparecer, é a primeira escolha para mapa legível por humano; para grafo consultável por agente, o Graphify continua sendo o do Orquestra. Comparação completa em [[mapas-de-codigo-para-agentes]].

## O que é

`haydenschmitty/floorplan`, de **Hayden Smith** (nome no perfil do GitHub e no `LICENSE`; a conta foi criada em 2026-10-27, o mesmo dia do repositório). Plugin para Claude Code e Codex: scripts Node sem dependências fazem a parte mecânica (achar repos, ler código em ~12 linguagens, casar requisições do front com endpoints, desenhar o mapa) e o agente escreve as descrições e decide as partes. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-10-27; **6.929 estrelas, 636 forks, 24 contribuidores**, 93 issues abertas; último push em 2026-11-16.
- Licença **MIT** (lida no `LICENSE`, "Copyright (c) 2026 Hayden Smith").
- Última release **v0.11.0** (GitHub, 2026-11-18; no `CHANGELOG.md` a data é 2026-11-16). Pré-1.0, 25 releases em 3 semanas.
- Saídas em `floorplan/` (fica fora do git): `architecture.json`, `graph.json`, `descriptions/`, `plan.json` (blueprint), `recent-work.json`, `query.mjs` (consulta ao `graph.json`: `overview`, `find`, `show`, `path`) e `serve.mjs` (servidor local em 127.0.0.1).
- Recursos: mapa com zoom (parte → arquivos → endpoints), Screens, Flows, Ask (pergunta ao mapa pelo Claude Code ou Codex, em modo só leitura), **Health check** (chave escrita no código, tabela Supabase com RLS desligado, regras do Firebase, webhook Stripe sem verificação, endpoint sem login), Recent work, Blueprint a partir de PRD (v0.3.0), exportação em um HTML, modo sem agente com `--json` (v0.7.0).
- Endpoints reconhecidos incluem Next.js, Supabase Edge Functions e **Laravel**; PHP puro desde a v0.11.0.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Autor "Hayden Smith", repo `haydenschmitty/floorplan` | Sim (o nome do usuário é `haydenschmitty`, o nome exibido é Hayden Smith) | perfil e `LICENSE` |
| Licença MIT | Sim | `LICENSE` |
| v0.3.0 de 29/10/2026 | Sim no CHANGELOG; a release do GitHub saiu em 2026-10-30 00:26 UTC | releases, CHANGELOG |
| v0.11.0 de 18/11/2026, ~6,9 mil estrelas, 634 forks | Sim (hoje 6.929 e 636) | `gh api` |
| Codex na v0.2.0, modo independente na v0.7.0, embed na v0.8.0 | Sim, mas 0.7.x e 0.8.0 **existem só no CHANGELOG**: não há release do GitHub entre v0.6.3 e v0.9.0 | CHANGELOG, releases |
| Issues #193, #195, #196 (descrições antigas, falso positivo ASP.NET, AJAX próprio), #177 (Symfony), #174 (sincronização), #169 (Go) | Sim, todas existem, abertas, com esse assunto. #193 também diz que PowerShell nunca é sinalizado; #194 (não citada) trata crates Rust lidos como pacote externo | issues lidas em 2026-11-26 |
| Comandos `claude plugin marketplace add …` / `claude plugin install floorplan@floorplan`, `codex plugin marketplace add haydenschmitty/floorplan` / `codex plugin add floorplan@floorplan` | Sim (o README usa `haydenschmitty/floorplan`, sem a URL `.git`) | README |
| `node floorplan/serve.mjs`, `--engine codex`, `--stop` | Sim | cabeçalho de `skills/floorplan/assets/serve.mjs` |
| `query.mjs`, `workflow.json`, `refresh.mjs`, `status.mjs`, JSONs listados | Sim (o `query.mjs` é gerado no `floorplan/` pelo build) | árvore do repo |
| MCP nativo não identificado | Correto: o README diz "no hooks, no MCP servers, no dependencies" | README, `docs/is-it-safe.md` |
| Node.js 18+ | Sim | README |
| Escreve só o `floorplan/` | Quase: no Claude Code, **se você aceitar**, acrescenta uma seção em `CLAUDE.local.md` (o relatório não diz) | README, `docs/is-it-safe.md` |
| Economia de tokens | Não há medição; o exemplo do relatório é hipotético, e o README não promete economia | README |

O README ainda informa que a única saída de rede do próprio Floorplan é a lista de espera opcional do "Floorplan Cloud" (e-mail), e que o código só sai da máquina como em qualquer uso do Claude Code ou Codex (o agente lê os arquivos pela sua conta).

## Quando usar

- **ERP Dias do Canto** (Laravel + React, ~3,4 mil arquivos na varredura do Semgrep): antes de uma mudança grande ou de explicar o sistema ao cliente, um mapa de partes, rotas e serviços externos. Conferir rotas Laravel reais contra o mapa (o projeto ainda tem falhas abertas em Symfony, ASP.NET e helpers de AJAX próprios).
- Codebase de cliente novo, para diagnóstico e proposta de modernização.
- Onboarding de outra pessoa no Encaixe ou no AsyncHub (Next.js + Supabase), se isso acontecer.

## Quando não usar

- **Orquestra:** o `AGENTS.md` já manda o agente consultar o Graphify (`graphify affected`). Dois mapas no mesmo repo é manutenção dobrada. Observação: em 2026-11-26 o atalho `graphify-out` do Orquestra apontava para uma pasta que não existe mais; o grafo precisa ser regerado.
- Segurança: o Health check acha RLS desligado e chave no código, mas não prova nada. O padrão é [[semgrep-guardian]] (skill semgrep-scan), e Strix em staging para autorização.
- Projeto pequeno: gerar e manter o mapa custa mais do que a busca simples.
- Arquitetura muito dinâmica (rotas e injeção montadas em runtime): o próprio repo tem issues de rota não detectada.

## Como usar

1. Não instalar agora. Com o gatilho, numa **cópia** do repositório, sem `.env`, `storage` ou credenciais.
2. Ler `docs/is-it-safe.md` e conferir os `CHECKSUMS.txt` da versão instalada; fixar a versão.
3. Instalar por uma rota só (Claude Code **ou** Codex). Recusar a seção no `CLAUDE.local.md` se não quiser o agente lembrando do mapa em toda sessão.
4. Gerar o mapa e conferir 5 a 10 rotas e dependências que você já conhece; anotar falsos positivos e omissões.
5. Só depois pensar em usar `graph.json`/`query.mjs` como contexto para outro agente.

## Riscos e custos

- **Maturidade:** 1 mês, pré-1.0, 25 releases em 3 semanas, 93 issues abertas. Formato dos JSONs pode mudar.
- **Custo:** o Floorplan é grátis; o primeiro mapa descreve cada arquivo e endpoint e consome a franquia do Claude ou do ChatGPT. Não medi.
- **Sigilo:** o ERP Dias do Canto é de escritório de advocacia. O mapa não manda nada além do que o agente já lê, mas o `floorplan/.cache/` guarda trechos do código (com segredos mascarados): não publicar nem exportar o HTML para fora sem revisar.
- **Dependência de uma pessoa:** autor único com conta nova; 24 contribuidores ajudam, mas o risco de abandono é real.

## Ver também

- [[mapas-de-codigo-para-agentes]] · [[graphify]] · [[semgrep-guardian]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan): README, `LICENSE`, `CHANGELOG.md`, releases, `docs/is-it-safe.md`, `docs/privacy-and-security.md`, `docs/unattended.md`, `docs/getting-started.md`, `skills/floorplan/assets/serve.mjs` e `query-cli.mjs` (lidos em 2026-11-26)
- Issues [#169](https://github.com/haydenschmitty/floorplan/issues/169), [#174](https://github.com/haydenschmitty/floorplan/issues/174), [#177](https://github.com/haydenschmitty/floorplan/issues/177), [#193](https://github.com/haydenschmitty/floorplan/issues/193)–[#196](https://github.com/haydenschmitty/floorplan/issues/196) (lidas em 2026-11-26)
- `/Users/murilo/Projetos/orquestra/AGENTS.md`, seção "Mapa do código (Graphify)" (lida em 2026-11-26)
- Relatório "Floorplan — Pesquisa técnica" (2026-11-26), tratado como dado
