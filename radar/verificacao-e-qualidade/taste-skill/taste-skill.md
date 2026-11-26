---
titulo: "Taste Skill (design-taste-frontend) — direção de arte anti-slop para landing pages"
resumo: "Skill MIT do Leonxlnx para sites institucionais e landing pages, hoje (v2.5.1) com scripts Node, starter, biblioteca de fotos e checagem em Chrome headless. A cópia instalada é de setembro, só o SKILL.md, sem os scripts que a versão atual exige. Sobrepõe o Impeccable (adotado) no mesmo pedido. Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, frontend, ui, design, skills]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: verificacao-e-qualidade
natureza: skill
quando_usar: "Não usar agora. Rever se o Impeccable, aplicado a uma landing page ou ao site institucional, entregar resultado genérico de forma repetida (registrado com antes e depois); aí testar a Taste Skill atual numa cópia do projeto, sozinha, nunca junto com o Impeccable."
quando_nao_usar: "Ao lado do Impeccable no mesmo pedido (duas skills anti-slop disparando juntas dão regras conflitantes); em UI de produto (dashboard, tabela, fluxo do Encaixe e do AsyncHub), que a própria skill exclui; com a cópia instalada de setembro, que referencia arquivos que não estão na pasta."
pre_requisito: "Evidência de que o Impeccable não resolve o caso, e a versão atual completa (com scripts/ e assets/), Node 22+ e Chrome."
---

# Taste Skill (design-taste-frontend)

> **Radar: ⛔ evitar.** Faz o mesmo trabalho do [[impeccable]] (tirar a "cara de IA" de landing page e site), que já está em adotar. Duas skills anti-slop com descrições parecidas disputam o mesmo pedido. Alternativa: Impeccable (`/impeccable shape`, `bolder`, `critique`).

## O que é

`Leonxlnx/taste-skill`: hoje é **uma** skill, `design-taste-frontend` ("tasteskill 2.5.1"), para sites de empresa, landing pages e portfólios; o README diz "Not dashboards, not data tables, not multi-step product UI". Na v2.5 ela classifica o negócio, sorteia paleta, par de fontes do Google e layout de hero, parte de `assets/starter.html`, usa fotos de uma biblioteca (Wikimedia Commons e Unsplash) e roda um checador em Chrome headless em vários tamanhos de tela, com um "finish gate" que também é Stop hook. Dados verificados via `gh api` em 2026-11-26:

- Licença **MIT**; criado em 2026-02-19; ~122 mil estrelas, 8.199 forks, ~27 contribuidores; release **v2.5.1** em 2026-11-07. Há também o app desktop TasteCode e patrocinadores no README.
- Requisitos da versão atual: Node 22+, Chrome/Edge/Chromium; ffmpeg opcional. Rede só para baixar fotos extras, Google Fonts e afins.
- As variantes antigas (`high-end-visual-design`, `minimalist-ui`, `gpt-taste`…) mudaram para `Leonxlnx/taste-skill-classics`.

### O que está instalado aqui

- `~/.agents/.skill-lock.json`: `design-taste-frontend`, origem `leonxlnx/taste-skill`, caminho `skills/taste-skill/SKILL.md`, instalada em **2026-09-22**.
- A pasta `~/.claude/skills/design-taste-frontend` tem **só o `SKILL.md`** (~1.200 linhas, 87 KB, cabeçalho "tasteskill: Anti-Slop Frontend Skill"), que cita `skills/taste-skill/blocks/`, pasta que não veio junto. A versão atual depende de `scripts/`, `assets/`, `library/` e `references/`. A cópia instalada é **anterior à v2.5 e incompleta**.
- Ela está ativa por descrição ("Anti-slop frontend skill for landing pages, portfolios, and redesigns"), e o `impeccable` instalado também ("bland designs…, landing pages…"). Num pedido de landing page, as duas podem disparar.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| Agent Skill em `SKILL.md`, sem API nem MCP | Parcial: sem API e sem MCP, mas a v2.5 roda scripts Node e Chrome headless; não é "só um SKILL.md". |
| Licença MIT | Confere. |
| "Algumas variantes orientam parâmetros de estilo" (dials) | Desatualizado: as variantes foram para `taste-skill-classics`; a v2.5 sorteia tokens e layout por tipo de negócio. |
| "Comparação da Subframe não é benchmark conclusivo" | Concordo; não li a comparação [INCERTO]. |
| "Não carregar junto com Impeccable por padrão" | Concordo, e por isso o veredito é evitar, não testar. |

## Quando usar

- Só se o Impeccable falhar de forma repetida e registrada numa landing page, e aí numa cópia do projeto, com a versão atual completa.

## Quando não usar

- Junto com o Impeccable.
- Em UI de produto (Encaixe, AsyncHub).
- Com a cópia instalada de setembro.

## Como usar

Nada a instalar. Ação sugerida ao Murilo (não executada): remover ou desativar a cópia de `~/.claude/skills/design-taste-frontend` para não disputar gatilho com o Impeccable; se um dia testar, instalar a v2.5 completa numa cópia do projeto.

## Riscos e custos

- Skill grande (87 KB na cópia instalada) entrando no contexto quando dispara.
- Gera dependência de fotos de banco e de Google Fonts, que podem conflitar com a marca da Async ([[tokens-css]]).
- Projeto de uma pessoa com patrocínio e app próprio (TasteCode); muda rápido.

## Ver também

- [[impeccable]] · [[emil-kowalski-skills]] · [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill): metadados, README e `skills/taste-skill/` via `gh api` (lidos em 2026-11-26)
- `~/.agents/.skill-lock.json` e `~/.claude/skills/design-taste-frontend/SKILL.md` (lidos em 2026-11-26, sem alterar)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 03
