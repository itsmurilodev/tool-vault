---
titulo: "Maestri — canvas infinito para orquestrar agentes de terminal (macOS)"
resumo: "App nativo de macOS (Evercraft Labs) que põe Claude Code, Codex e OpenCode como terminais num canvas, ligados entre si, a notas e a navegadores. Já está instalado com as skills maestri-*. Testar como o orquestrador único; proprietário, Pro US$ 18 uma vez."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, macos]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: testar
categoria: plataformas-de-agentes
natureza: ferramenta
quando_usar: "Tarefa que se divide em papéis que conversam (implementador + revisor, front + back, scout + builder), ou experimento arriscado num floor isolado; um agente coordena os outros pelo CLI maestri."
quando_nao_usar: "Tarefa única ou pequena (uma sessão basta); trabalho fora do Mac; quando já estiver usando Orca ou outro orquestrador no mesmo projeto; roles e presets com --dangerously-skip-permissions."
pre_requisito: "macOS 15.4+ em Apple Silicon (Ombro pede macOS 26); agentes já instalados e logados; skills maestri-* (já em ~/.claude/skills)."
---

# Maestri

> **Radar: 🧪 testar.** Já instalado na sua máquina e com as skills `maestri-*` ligadas. É o candidato a orquestrador único; falta provar num projeto real que o ganho de dividir papéis paga o custo de tokens e de revisão.

## O que é

- App nativo de macOS da **Evercraft Labs** (termos regidos pela lei brasileira, atualizados em 2026-10-12). Não é agente: é a camada em volta dos agentes que você já tem (Claude Code, Codex, OpenCode ou shell puro).
- **Proprietário.** Os termos proíbem copiar, modificar e fazer engenharia reversa. Não há repositório público.
- Cada terminal é um nó num canvas infinito. Você liga nós com "cordas", e um agente passa a mandar prompt para o outro (`maestri ask`), ler a saída (`maestri check`) e escrever em notas (Markdown).
- Conceitos que importam:
  - **Floor:** cópia isolada do workspace inteiro via APFS copy-on-write; com `--branch` vira uma git worktree própria. `maestri floor land` traz o branch de volta.
  - **Role:** instrução reutilizável por terminal (CLAUDE.md/AGENTS.md + `role.json`).
  - **Band:** grupo de terminais em que todos falam com todos.
  - **Partitura:** layout salvo (agentes, papéis, notas e cordas) para reaproveitar um time.
  - **Portal:** navegador, simulador iOS, emulador Android ou celular real dentro do canvas, que o agente dirige.
  - **Routines:** comandos e lembretes agendados. **Computer use:** o agente usa apps do Mac em segundo plano, pedindo antes.
  - **Ombro:** assistente no próprio aparelho (Apple Foundation Models) que resume tarefas terminadas.
- **Preço (site oficial):** Free com 1 workspace e agentes ilimitados, "all features included"; **Pro US$ 18, pagamento único**, workspaces ilimitados, até 2 dispositivos, 7 dias grátis. Teams até 100 seats, sem preço publicado. O Setapp também lista o app. [INCERTO] O preço do Setapp não foi conferido na fonte.
- **Privacidade (afirmação do fornecedor, não auditada):** "zero telemetry", tudo local, sem conta. O próprio site avisa que os agentes mandam dado aos provedores deles e que o Maestri não controla esse tráfego.

## Quando usar

- Dividir uma feature em papéis que precisam conversar: um implementa, outro revisa (Claude Code pede revisão ao Codex, por exemplo).
- Experimento arriscado longe do checkout principal: crie um floor com branch, recrute o agente nele, aterrisse só se der certo.
- Verificar UI com um portal ligado ao agente, em vez de cada agente abrir o próprio navegador.
- Rodar dois agentes em contas diferentes (`--account`) para dividir o limite de uso entre assinaturas.

## Quando não usar

- Bug pequeno, ajuste de texto ou pergunta: uma sessão normal do Claude Code é mais barata.
- Mais de 3 ou 4 agentes simultâneos com você como único revisor: o gargalo vira a sua revisão (ver [[agentes-em-nuvem-vs-worktrees]]).
- Ao lado do [[orca]] ou de outro orquestrador no mesmo projeto: são concorrentes, escolha um.
- Quando você vai delegar e sair, em vez de acompanhar: isso é a camada de bots ([[openmausbot]]). Para continuar com o notebook fechado, [[claude-code-na-nuvem]].

## Como usar bem

1. **Comece pelo Free.** Um workspace basta para provar o fluxo; pague o Pro só quando precisar de vários projetos abertos.
2. **Reuse antes de recrutar.** Rode `maestri list` antes de qualquer `maestri recruit`. Cada recruta é uma sessão de modelo a mais gastando tokens.
3. **Dois papéis, não dez.** O par mais útil é implementador + revisor com papéis escritos (`maestri role create`). O revisor só aponta achados, sem editar arquivo.
4. **Experimento vai para floor com branch:** `maestri floor create "Experimento" --branch feat/ideia`, recrute com `--floor`, revise o diff e só então `maestri floor land`.
5. **Peça retorno explícito.** Termine toda tarefa delegada com a linha de volta (`maestri ask "Seu nome" "<resultado>"`) e mantenha `maestri floor status` atualizado, em vez de ficar checando cada agente.
6. **Contexto compartilhado em nota**, não em prompt repetido: ligue uma nota `spec` aos agentes e cite o nome dela no role.
7. **Salve o time que funcionou como partitura** e reaproveite no próximo projeto.
8. **Prove a entrega:** o agente revisor e o portal não substituem os cenários de verificação de [[prompt-com-cenarios-de-verificacao]].

## Riscos e custos

- **Lock-in leve:** proprietário e só macOS. Sair é fácil porque os agentes e o repositório continuam seus; o que se perde são partituras e layout.
- **Tokens:** cada agente conectado é uma sessão inteira. Dois agentes conversando consomem bem mais que um.
- **Presets com permissão total:** a skill `maestri-manager` mostra exemplos com `--dangerously-skip-permissions` e `--yolo`. Não use isso em preset padrão: um agente recrutado roda com o seu usuário e as suas credenciais.
- **Computer use e portais** ampliam o alcance do agente para apps logados no Mac. Ligue só quando a tarefa pedir.
- **Estabilidade:** há relato no Product Hunt de canvas travando depois de um tempo (terminais seguem rodando, mas não arrastam). Não verificado.

## Ver também

- [[orquestradores-de-agentes]] (comparação e regra de escolha) · [[orca]] · [[agentes-em-nuvem-vs-worktrees]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]
- Skills instaladas pelo app, fora do vault: `~/.claude/skills/maestri`, `maestri-manager`, `maestri-workspace`, `maestri-portal`, `maestri-routines`, `maestri-computer`.

## Fontes

- [Site oficial](https://www.themaestri.app/en), [docs](https://www.themaestri.app/en/docs), [termos](https://www.themaestri.app/en/terms) — lidos em 2026-11-15. A página `/en/pricing` deu 404; preço tirado da seção de preços da home.
- [Product Hunt](https://www.producthunt.com/products/maestri) — relatos de usuários, 2026-11-15.
- `~/.claude/skills/maestri-manager/SKILL.md` — comandos `recruit`, `band`, `floor`, `partitura`, `role`, lido em 2026-11-15.
