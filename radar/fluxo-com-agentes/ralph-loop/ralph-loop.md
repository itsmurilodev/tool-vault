---
titulo: "Ralph Loop — repetir o mesmo prompt num laço até o agente declarar pronto"
resumo: "Técnica do Geoffrey Huntley (while :; do cat PROMPT.md | claude-code; done) e plugin oficial ralph-loop, que usa um Stop hook para devolver o mesmo prompt. Sem limite de iterações por padrão e com 'pronto' declarado pelo próprio agente; o autor só usa em projeto do zero. O /goal nativo faz o mesmo com avaliador separado. Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/fluxo-com-agentes, agentes, loop, verificacao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: fluxo-com-agentes
natureza: pratica
quando_usar: "Não usar. Para 'continue até a condição valer', usar o /goal do Claude Code com condição mensurável (teste, build, contagem), ou um Stop hook com script determinístico; os dois com limite externo."
quando_nao_usar: "Em código existente (o próprio autor recusa); sem limite de iterações; com 'pronto' por frase do agente em vez de teste; com permissão ampla e sem worktree isolada; junto com /goal ou outro Stop hook na mesma sessão."
pre_requisito: "Nenhum: não adotar."
---

# Ralph Loop

> **Radar: ⛔ evitar.** A ideia útil (só para quando há "contrapressão": teste, tipo, lint) já está nas suas práticas. O mecanismo é pior que o nativo: o plugin não tem limite por padrão e para quando o próprio agente escreve a frase combinada. Alternativa: `/goal` com condição verificável, ou Stop hook com script.

## O que é

- **A técnica** (Geoffrey Huntley, ghuntley.com/ralph, 2025-07-14): `while :; do cat PROMPT.md | claude-code ; done`. Exige specs escritas antes, um plano que o agente atualiza (`fix_plan.md`), **um item por volta**, subagentes para busca, e "backpressure" (testes, type checker, análise estática) para o laço convergir. O próprio autor avisa: o resultado depende do operador, o agente tende a deixar placeholder e a duplicar implementação, você pode acordar com código que não compila, e ele diz que não usaria Ralph num código existente (espera ~90% de um projeto do zero).
- **O plugin** `ralph-loop` em `anthropics/claude-plugins-official` (Apache-2.0, repositório com ~48 mil estrelas): `/ralph-loop "<prompt>" --max-iterations <n> --completion-promise "<texto>"` e `/cancel-ralph`. Um **Stop hook** bloqueia a saída e devolve **o mesmo prompt**. Por padrão `--max-iterations` é **ilimitado**, e o laço termina quando o agente escreve `<promise>COMPLETE</promise>` (ou o texto escolhido).
- Não está instalado aqui (`~/.claude/plugins/installed_plugins.json`).

### Por que o /goal nativo cobre melhor

Pela documentação do Claude Code (code.claude.com/docs/en/goal, lida em 2026-11-26): `/goal <condição>` mantém a sessão trabalhando e, **depois de cada turno, um modelo separado** verifica se a condição vale; para quando confirma, quando julga impossível ou num erro que exige você. A doc avisa que o avaliador não roda comandos nem lê arquivos sozinho: julga pelo que apareceu na conversa, então a condição precisa ser algo que a saída prove ("todos os testes em `test/auth` passam"). Para checagem determinística de verdade, a doc indica o **Stop hook** com script (exit code 2 bloqueia a parada; o campo `stop_hook_active` serve para não entrar em laço).

| | Ralph (plugin) | `/goal` | Stop hook com script |
| --- | --- | --- | --- |
| Quem decide "pronto" | O próprio agente, por frase | Outro modelo, pela transcrição | O seu script (teste, build) |
| Limite padrão | Nenhum | Para em impossível ou erro | O que você programar |
| Escopo | Sessão | Sessão | Todas as sessões do escopo do settings |

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "Repetir execução sobre tarefa bem definida; plugin ralph-loop" | Confere. |
| "Experimental; distinguir sessões persistentes de reinicializadas" | Correto: o original reinicia o processo a cada volta (contexto limpo); o plugin repete **na mesma sessão**. |
| "Não sobrepor /goal e Ralph/Stop Hook sem conhecer interações" | Correto; os dois disparam depois de cada turno. |
| `/goal` "definir meta e repetir rodadas com avaliação por modelo" | Confere (doc oficial). |
| Stop hook "código 2 pode solicitar continuação; considerar stop_hook_active" | Confere (doc de hooks). |
| Não citado | Plugin sem limite de iteração por padrão; "pronto" é autodeclarado; o autor da técnica só usa em projeto do zero. |

## Quando usar

- Não usar. Se a vontade é "deixa rodando até passar", escreva a condição verificável e use `/goal` em worktree isolada, ou um Stop hook que roda `npm test && npm run build`.

## Quando não usar

- Encaixe, AsyncHub, site, Orquestra: todos são código existente.
- Sem teste que falhe de verdade (sem contrapressão, o laço só gasta).

## Como usar

Não instalar. Ver [[engenharia-de-contexto-e-avaliacao-de-agentes]] para a política de parada (máximo de tentativas, parar sem progresso, só nova tentativa com evidência nova).

## Riscos e custos

- Gasto sem teto (iteração ilimitada por padrão) contra a janela de uso da assinatura.
- Agente com permissão ampla repetindo por horas em código real.
- Critério de parada que o próprio agente controla.

## Ver também

- [[superpowers]] · [[prompt-com-cenarios-de-verificacao]] · [[pstack-verificacao]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-fluxo-com-agentes]] · [[catalogo-do-radar]]

## Fontes

- [ghuntley.com/ralph](https://ghuntley.com/ralph/) (post de 2025-07-14, lido em 2026-11-26)
- [anthropics/claude-plugins-official — plugins/ralph-loop](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop): README via `gh api` (lido em 2026-11-26)
- [code.claude.com/docs/en/goal](https://code.claude.com/docs/en/goal) e [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks) (lidos em 2026-11-26)
- Relatório "Agentes de IA, automação e loops de verificação" (pesquisa de 2026-11-26), capítulo 04
