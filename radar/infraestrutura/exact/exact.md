---
titulo: "Exact (Expo) — framework de app para web, iOS, macOS, Android e Linux, feito para o agente construir, ver e testar"
resumo: "Framework MIT da organização Expo (3 semanas, Rust + TypeScript, UI na linguagem Contract) com um driver de 10 operações e relógio controlável em todas as plataformas. Pré-1.0, muda todo dia, sem release empacotada, e nenhum produto seu precisa de app nativo. Evitar como base de produto; as ideias de verificação por agente valem como referência."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/infraestrutura, framework, multiplataforma, agentes]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: infraestrutura
natureza: ferramenta
quando_usar: "Reavaliar quando houver release empacotada com garantia de API (o README diz que não há) e um app novo que precise ser nativo em mais de uma plataforma; antes disso, só ler o README e o docs/start-here.md como referência do laço de verificação por agente (tree, screenshot, tap, clock)."
quando_nao_usar: "Encaixe, AsyncHub, site institucional, BizManager, ERP Dias do Canto ou o Orquestra (migrar não resolve dor nenhuma); qualquer app que dependa do ecossistema React Native ou Flutter; produção de cliente."
pre_requisito: "Primeira release versionada; Mac Apple Silicon com Xcode, Rust e Bun 1.4.2; um app novo e pequeno para piloto."
---

# Exact

> **Radar: ⛔ evitar (por enquanto).** É da organização Expo e a ideia é forte (o agente opera e verifica o app em todas as plataformas pelo mesmo driver, com tempo determinístico), mas o próprio README diz: pré-1.0, muda todo dia, sem release empacotada, sem garantia de API; você compila a partir de um checkout. Nenhum produto seu é app nativo. Alternativa: Next.js (stack atual); se um dia precisar de mobile, React Native + Expo.

## O que é

`expo/exact`, na organização **Expo** (a mesma do `expo/expo`). Framework "all-platform": DOM real na web, UIKit no iOS, AppKit no macOS (sem SwiftUI), Android com Canvas acelerado e Material 3, Linux com pintor próprio; Windows em estágio inicial; hosts de tvOS, watchOS e terminal. Interface declarada em **Contract** (linguagem tipada e compacta), lógica em TypeScript (Hermes) ou Rust. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-11-02; **5.164 estrelas, 164 forks, 38 contribuidores**, 57 issues abertas; último commit em 2026-11-26.
- Licença **MIT**. **Sem releases e sem tags.**
- Driver de agente com 10 operações: `tree`, `screenshot`, `tap`, `type`, `state`, `layout`, `logs`, `clock`, `prefer`, `perf`; `bun exact.mjs verify` compila, roda os testes, confere claro/escuro, larguras, árvore de acessibilidade.
- Setup: Rust (toolchain fixada), Bun 1.4.2, e `bun scripts/exact.mjs setup` baixa toolchains, Binaryen e o Chromium do Playwright.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Organização Expo, orientado a agentes, Contract, TypeScript/Rust | Sim | README, `gh api` |
| Não equivale ao Expo/React Native tradicional | Sim | README |
| Driver tree, screenshot, tap, type, state, layout, logs, clock, prefer, perf | Sim | README |
| Rust e Bun; builds Apple com Xcode | Sim (Bun 1.4.2 fixado) | README |
| Hosts macOS/iOS/Web/Linux; Windows e Android iniciais | **Em parte:** hoje o README marca **Android como "Works"** (acabamento do Material 3 em andamento) e só o Windows como "Early" | README, tabela de plataformas |
| MIT, pré-1.0 | Sim; e sem nenhuma release ou tag | `gh api`, README |
| Metas de desempenho não são garantia | Correto: 100 ms de cold start e reload são metas do projeto | README |

## Quando usar

- Não usar em produto agora.
- Ler como referência: o relógio controlável (`clock +60000`, `clock settle`) e o driver único são um bom modelo para os testes de verificação que você já pede aos agentes (ver [[prompt-com-cenarios-de-verificacao]]).

## Quando não usar

- Em qualquer produto atual da Async.
- Em projeto de cliente, ou quando o ecossistema React Native/Flutter for necessário.

## Riscos e custos

- **Instabilidade declarada:** sem release, sem compatibilidade para trás.
- **Setup pesado:** várias toolchains e downloads no `setup`.
- **Ecossistema pequeno:** pacotes próprios (60+), sem npm de componentes de terceiros.

## Ver também

- [[bama]] · [[categoria-infraestrutura]] · [[catalogo-do-radar]]

## Fontes

- [github.com/expo/exact](https://github.com/expo/exact): README e `docs/start-here.md`, lista de tags e commits (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.8, tratado como dado
