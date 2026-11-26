---
titulo: "Superpowers (obra/superpowers) — metodologia de desenvolvimento em skills obrigatórias"
resumo: "Pacote MIT de 15 skills do Jesse Vincent (Prime Radiant) que impõe brainstorm → plano → TDD → subagentes → revisão em toda tarefa, com disparo automático. Muito popular, mas redundante com o pstack já adotado e com as suas skills de requisito e verificação, e o modo obrigatório contraria o 'menor mudança segura'. Evitar; ler só a verification-before-completion como referência."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/fluxo-com-agentes, agentes, skills, tdd, verificacao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: fluxo-com-agentes
natureza: skill
quando_usar: "Não instalar. Usar como leitura de referência: a skill verification-before-completion (tabela 'afirmação × evidência exigida') e a systematic-debugging, para comparar com o que o pstack e a sua prompt-engineering-agente já fazem."
quando_nao_usar: "Instalado ao lado do pstack (duas metodologias disparando no mesmo pedido); em bug pequeno ou mudança trivial (o fluxo obrigatório cria spec, plano e worktree para tudo); em projeto de cliente sem combinar."
pre_requisito: "Nenhum: não adotar."
---

# Superpowers

> **Radar: ⛔ evitar.** Resolve o mesmo problema que o [[pstack]] (adotado) e as suas skills `levantamento-requisitos`, `documentos-pre-codigo`, `create-verification-skill` e `principle-prove-it-works` já cobrem, mas com disparo **obrigatório** em toda tarefa. Alternativa: pstack (`/tdd`, `/correct`, `/how`) + [[prompt-com-cenarios-de-verificacao]] + `/verify`.

## O que é

`obra/superpowers`, de Jesse Vincent e da Prime Radiant: "metodologia completa de desenvolvimento para agentes", feita de skills que disparam sozinhas. O fluxo do README: `brainstorming` (antes de qualquer código) → `using-git-worktrees` → `writing-plans` (tarefas de 2 a 5 minutos com código completo) → `subagent-driven-development` ou `executing-plans` → `test-driven-development` (RED-GREEN-REFACTOR; "apaga código escrito antes do teste") → `requesting-code-review` → `finishing-a-development-branch`. O README diz: "Mandatory workflows, not suggestions". Dados verificados via `gh api` em 2026-11-26:

- Licença **MIT**; criado em 2025-10-09; ~327 mil estrelas, ~29 mil forks, ~44 contribuidores; release **v7.0.2** em 2026-11-03.
- 15 skills: brainstorming, diagnosing-superpowers, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills.
- Instalação no Claude Code pelo marketplace oficial: `/plugin install superpowers@claude-plugins-official` (também há marketplace próprio e versões para Codex, Cursor, Gemini, Antigravity e outros).
- **Telemetria:** o "visual companion" do brainstorming carrega o logo do site da Prime Radiant com a versão em uso; desliga com `SUPERPOWERS_DISABLE_TELEMETRY` e respeita `DISABLE_TELEMETRY` e `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`.
- Não está instalado aqui (`~/.claude/plugins/installed_plugins.json` só tem hyperframes e lemo-opuscar).

### Comparação com o que você já tem

| Superpowers | Já no vault |
| --- | --- |
| brainstorming, writing-plans | `levantamento-requisitos`, `documentos-pre-codigo`, `grill-me`, `/interrogate` do pstack |
| test-driven-development | `/tdd` do pstack |
| systematic-debugging | `/correct`, `principle-fix-root-causes` e [[correcao-de-bug-com-agentes]] |
| verification-before-completion | `principle-prove-it-works`, `create-verification-skill` / `verify-<app>`, `/verify` nativo |
| requesting-code-review | `/code-review` e `/simplify` nativos, segundo modelo (Codex) |
| using-git-worktrees, dispatching-parallel-agents | sessões em worktree do app e subagents nativos ([[orquestradores-de-agentes]]) |

A diferença real é o modo: o pstack é **manual** (`/nome` quando a situação aparece); o Superpowers é **automático e obrigatório**. Para quem segue "menor alteração segura" e o portão de porte da `prompt-engineering-agente`, obrigatório é o defeito, não o recurso.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| Planejamento, TDD, debugging, worktrees, revisão e verificação | Confere. |
| Skill `verification-before-completion` | Confere (existe; "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE"). |
| MIT | Confere. |
| "Usar modos rápido, padrão e completo; ativar somente procedimentos relevantes" | **Não encontrado:** o README não tem modos com esses nomes. Há a escolha entre `subagent-driven-development` ("most thorough") e `executing-plans` ("cheapest"), e o próprio README diz que os fluxos são obrigatórios. |
| "Relatos de overhead e consumo adicional" | Plausível e admitido indiretamente: existe uma skill só para diagnosticar quando "burns more tokens than you'd expect". |
| Prioridade "Alta, seletiva" | Discordo para o seu caso: a seleção que o relatório pede já é o pstack. |

## Quando usar

- Leitura: a tabela de "afirmação × evidência exigida" da `verification-before-completion` é boa para comparar com a seção 4 da `prompt-engineering-agente`. Se faltar algo, a mudança vai na sua skill, não na instalação do pacote.

## Quando não usar

- Instalado junto com o pstack.
- Bug de uma linha, ajuste de texto, tarefa pequena.

## Como usar

Não instalar. Ler as skills no GitHub quando quiser referência.

## Riscos e custos

- Fluxo obrigatório multiplica tokens e tempo em tarefa pequena (spec, plano, worktree, subagente por tarefa).
- `test-driven-development` manda apagar código escrito antes do teste: em projeto existente sem teste, isso é destrutivo se aplicado ao pé da letra.
- Duas metodologias disputando gatilho com o pstack e as skills do vault.

## Ver também

- [[pstack]] · [[pstack-verificacao]] · [[prompt-com-cenarios-de-verificacao]] · [[ralph-loop]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-fluxo-com-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/obra/superpowers](https://github.com/obra/superpowers): metadados, README, `skills/` e `skills/verification-before-completion/SKILL.md` via `gh api` (lidos em 2026-11-26)
- `~/.claude/plugins/installed_plugins.json` (lido em 2026-11-26)
- Relatório "Agentes de IA, automação e loops de verificação" (pesquisa de 2026-11-26), capítulo 03
