---
titulo: "Skills do Emil Kowalski — design engineering, animação e microinteração para agentes"
resumo: "Pacote MIT de 20 skills (emil-design-eng, animate, review-animations, gestures, pick-ui-library…) do autor do Sonner e do Vaul. Só a principal está instalada, desde 2026-09-22, numa cópia antiga sem gatilho claro e sem uso registrado. Instalada não é adotada: avaliar no refinamento de componente interativo, depois do Impeccable."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/verificacao-e-qualidade, frontend, ui, animacao, skills]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: verificacao-e-qualidade
natureza: skill
quando_usar: "Gatilho: componente interativo do Encaixe, AsyncHub ou site (modal, sheet, toast, menu, transição de tela, gesto no mobile) já funciona e o movimento parece duro ou genérico; chamar emil-design-eng (ou review-animations) numa etapa de refinamento, depois do Impeccable."
quando_nao_usar: "Em tela densa de dados (tabelas e painéis do AsyncHub), onde animação atrapalha; antes de a funcionalidade estar pronta; como agente permanente ou carregada em toda tarefa de UI; ao mesmo tempo que o comando animate do Impeccable no mesmo componente."
pre_requisito: "Componente funcionando, respeito a prefers-reduced-motion, e atualizar a cópia instalada (a de 2026-09-22 é anterior à descrição atual com gatilho)."
---

# Skills do Emil Kowalski

> **Radar: ⏳ avaliar.** O conteúdo é bom e específico (curvas, durações, origem de popover, o que não animar), e a skill principal já está no seu `~/.claude/skills`. Mas não há registro de uso nem dor de animação medida. Fica para a etapa de refinamento, sob demanda.

## O que é

`emilkowalski/skills` (Emil Kowalski, ex-Vercel e Linear, autor de Sonner e Vaul): coleção de skills de *design engineering*. Dados verificados via `gh api` em 2026-11-26:

- Licença **MIT** ("Copyright (c) 2026 Emil Kowalski"); criado em 2026-03-16; ~60 mil estrelas, 3.561 forks, 3 contribuidores; sem releases (atualiza direto na `main`, último push 2026-11-15).
- **20 skills** em `skills/`: `emil-design-eng` (a principal), `animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`, `find-animation-opportunities`, `gestures`, `improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`, `prototype`, `remove-animations`, `review-animations`, `write-swift`.
- Instalação oficial: `npx skills@latest add emilkowalski/skills`.

### O que está instalado aqui

- `~/.agents/.skill-lock.json` registra `emil-design-eng` com origem `emilkowalski/skills`, instalada em **2026-09-22** (mesma leva que `impeccable` e `design-taste-frontend`). Pasta real em `~/.claude/skills/emil-design-eng` (não é link para o vault, sem `LICENSE`).
- **A cópia está desatualizada.** Comparando com a `main`: a descrição instalada é só "This skill encodes Emil Kowalski's philosophy…", sem dizer quando usar; a atual diz "Use when building or reviewing a UI component's interactions and polish … and no narrower skill fits". O corpo também mudou (`framer-motion` → `motion/react`, exceções de duração para modal, drawer e toast).
- Não encontrei no vault nenhuma nota, PR ou ficha que registre uso. **Instalada não é adotada.**

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "email kowalski" interpretado como Emil Kowalski Skills | Interpretação correta: o repositório existe e é dele. |
| Capacidades design engineering, animate/choreograph, gestures, prototyping, animation vocabulary, pick a UI library | Confere: todas existem como skills. Faltaram `review-animations`, `improve-animations`, `remove-animations`, `animate-expo` e `apple-design`. |
| `npx skills@latest add emilkowalski/skills` | Confere (README). |
| Licença MIT | Confere. |
| "Usar junto do Impeccable numa etapa específica de refinamento; não criar agente permanente" | Concordo. |

## Quando usar

- Refinamento de componente interativo pronto: `review-animations` para auditar, `emil-design-eng` para decidir curva e duração.
- `pick-ui-library` antes de escolher biblioteca de componente num projeto novo (cruzar com [[bibliotecas-de-ui]]).

## Quando não usar

- AsyncHub com tabela e painel denso: movimento custa leitura.
- Junto com `/impeccable animate` no mesmo componente: escolha uma fonte de regra por passada.
- Antes da funcionalidade existir.

## Como usar

1. Atualizar a cópia instalada (ação do Murilo; esta ficha não instala nada) para ganhar a descrição com gatilho.
2. Chamar pelo nome na etapa de polimento; conferir `prefers-reduced-motion` e desempenho no celular.
3. Registrar aqui o resultado do primeiro uso real (sobe para testar ou cai).

## Riscos e custos

- Só o custo de tokens da skill (a principal tem ~680 linhas).
- Três contribuidores e sem releases: conteúdo muda sem versão; fixar o hash ao atualizar.
- Gosto pessoal de um autor; não substitui o design system da Async ([[tokens-css]]).

## Ver também

- [[impeccable]] · [[taste-skill]] · [[bibliotecas-de-ui]] · [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills): metadados, README, `LICENSE`, `skills/` e `skills/emil-design-eng/SKILL.md` via `gh api` (lidos em 2026-11-26)
- `~/.agents/.skill-lock.json` e `~/.claude/skills/emil-design-eng/SKILL.md` (lidos em 2026-11-26, sem alterar)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 02
