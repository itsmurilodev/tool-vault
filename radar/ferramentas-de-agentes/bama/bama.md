---
titulo: "BAMA (Build Any Mac App) — 21 skills para o agente pesquisar, planejar, construir e verificar app nativo de macOS em Swift"
resumo: "Pacote MIT de skills e plugin de Claude Code e Codex (Dave Ebbelaar, Datalumina) que leva um app macOS em Swift/SwiftUI da ideia ao Dock, com snapshots claro/escuro e testes a cada história. Exige macOS 26+ e Swift 6.2, e nenhum projeto seu é app nativo de Mac (o Orquestra é Electron). Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, skills, macos, swift]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: skill
quando_usar: "Gatilho: você decidir construir um app nativo de macOS em Swift (utilitário de barra de menus, launcher, monitor) para você ou para cliente; aí instalar por uma rota só e seguir new-mac-app → user-stories → improve-loop num repositório novo."
quando_nao_usar: "No Orquestra ou em qualquer app Electron, web ou multiplataforma (as skills são Swift/SwiftUI/AppKit); para clonar a interface ou a marca de um app de terceiro (a skill clone e a design-from-app fazem isso a partir de screenshots); instalando pelas duas rotas (duplica as skills); em Mac abaixo do macOS 26."
pre_requisito: "Decisão de fazer app nativo de Mac; macOS 26+, Swift 6.2 e as ferramentas de linha de comando do Xcode; para distribuir, conta de desenvolvedor Apple (assinatura e notarização)."
---

# BAMA

> **Radar: ⏳ avaliar.** O método é bom e verificável (uma história por commit, snapshot de cada tela em claro e escuro, testes antes do commit), mas é só para app nativo de Mac em Swift, e não há nenhum na sua fila. O app de Mac que você tem, o Orquestra, é Electron.

## O que é

`daveebbelaar/bama`, de Dave Ebbelaar (fundador da Datalumina). **Não é framework nem runtime**: são 21 skills em cinco etapas (start, plan, code, design, ship), também empacotadas como plugin de Claude Code e Codex. Há um irmão para Windows (`daveebbelaar/bawa`). Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-10-24; **1.984 estrelas, 242 forks, 3 contribuidores**, 3 issues abertas; último push em **2026-11-05** (3 semanas parado).
- Licença **MIT**. Última release `bama--v1.1.1` (2026-11-05).
- Requisitos do README: macOS 26+, Swift 6.2, sem a interface do Xcode.
- Skills: `bama` (roteador), `app-brief`, `new-mac-app`, `research`, `clone`, `user-stories`, `swift-swiftui`, `os-integrations`, `performance`, `improve-architecture`, `agent-cli`, `ux-design`, `mac-design`, `design-system`, `layout-grid`, `design-kit`, `design-from-app`, `app-icon`, `build-and-verify`, `test-mac-app`, `improve-loop`. A pasta `specs/` traz 12 planos de apps pequenos.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Conjunto de skills, não framework | Sim | README |
| `npx skills@latest add daveebbelaar/bama` | Sim; também `/plugin marketplace add daveebbelaar/bama` + `/plugin install bama@bama` no Claude Code e `codex plugin marketplace add` no Codex | README |
| Skills research, user-stories, design-system, build-and-verify, improve-architecture, improve-loop, agent-cli | Sim, mas são **7 de 21** | `skills/` |
| MIT | Sim | `gh api` |
| Swift, Xcode, SDKs Apple; assinatura e notarização para distribuir | Sim (o README pede macOS 26+ e Swift 6.2, o relatório não cita as versões) | README |
| Risco de reproduzir marca ou interface de terceiros | Correto e central: o slogan é "veja um app de que gosta e reconstrua como seu" | README |

## Quando usar

- App nativo de Mac novo, pequeno, com critérios de aceitação claros. O par `build-and-verify` + `test-mac-app` é o que mais vale: o agente vê cada tela antes do commit.
- Como leitura, sem instalar: o laço "uma história por commit com snapshot e teste" é a mesma ideia de [[prompt-com-cenarios-de-verificacao]] aplicada a app nativo.

## Quando não usar

- App Electron (Orquestra), web (Encaixe, AsyncHub, site) ou multiplataforma.
- Para copiar app de terceiro. Só o seu próprio app ou com autorização; mesma regra do [[craft-anything]].

## Como usar

1. Escolher **uma** rota de instalação por agente (o README avisa que duas rotas instalam tudo em dobro).
2. Começar por `/bama` num repositório vazio; seguir `new-mac-app` → `user-stories` → `improve-loop`.
3. Se for trazer para o vault, copiar sem alterar e com o `LICENSE`, como as outras skills de terceiros.

## Riscos e custos

- **Manutenção:** 3 contribuidores, parado desde 2026-11-05.
- **Contexto:** 21 skills ocupam a lista de skills do agente; instalar só quando houver o app.
- **Custo:** grátis; conta de desenvolvedor Apple para distribuir fora da sua máquina.

## Ver também

- [[exact]] · [[craft-anything]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/daveebbelaar/bama](https://github.com/daveebbelaar/bama): README, pasta `skills/`, releases (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.7, tratado como dado
