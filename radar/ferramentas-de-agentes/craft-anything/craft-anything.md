---
titulo: "Craft Anything — estuda um site, app ou jogo e faz um agente reconstruir a sua versão (ArtCraft)"
resumo: "Motor em Rust (Apache-2.0, alfa, de 2026-10-31) com 320 ferramentas de inspeção via CLI e MCP: estuda o alvo, o Claude Code constrói um projeto novo e ele compara com o original até ficar parecido. Avaliar: útil para migrar site legado de cliente que é dono dele, arriscado para copiar terceiros."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, engenharia-reversa, mcp]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Cliente da Async que é dono de um site ou app legado sem código-fonte acessível e quer migrar para a stack nova: modo Clean room reconstrói layout e comportamento a partir do site no ar, e a comparação em 3 larguras de tela mede o quanto ficou igual."
quando_nao_usar: "Clonar site, app ou marca de concorrente ou de terceiro; modo Deep em software que você não tem direito de examinar; projeto com código-fonte disponível (migre o código); 'always allow' para npm em projeto gerado."
pre_requisito: "Autorização escrita do dono do alvo; Claude Code logado; projeto numa pasta isolada; instalação de dependência com --ignore-scripts quando possível."
---

# Craft Anything

> **Radar: ⏳ avaliar.** Ferramenta nova e alfa, mas com um gatilho real na Async: migrar site antigo de cliente. Para "copiar o site de alguém", não use.

## O que é

- Repositório [`storytold/craft-anything`](https://github.com/storytold/craft-anything), da organização **ArtCraft** (getartcraft.com, conta de 2021). **Apache-2.0** (há também `LICENSE-MIT` no repositório). Escrito em Rust.
- Números de 2026-11-15 (API do GitHub): criado em **2026-10-31**, ~32,9 mil estrelas, ~6,7 mil forks, ~99 contribuidores, 373 issues abertas, release `v0.6.1` de 2026-11-12. Estrelas demais para duas semanas de vida, mas os forks e contribuidores indicam uso real. É da família do REA (Reverse Engineer Anything).
- **Status declarado: alfa.** Funciona hoje: app desktop, CLI e servidor MCP; o fluxo completo com **Claude Code** como construtor; comparação de site em 3 larguras; jogo em Unity, Unreal ou Godot; modo Deep com Ghidra. Parcial: Codex e outros agentes ("built, not yet run live").
- Como funciona, em 4 passos: **Study** (inspeciona o alvo) → **Build** (o seu Claude Code cria um projeto novo na stack pedida) → **Check** (compara com o original e lista diferenças) → **Ready** (você abre, testa ou pede ajuste).
- Dois modos:
  - **Clean room (padrão):** não lê código nem arquivos do original. Trabalha com o que um visitante vê: screenshots, texto visível, layout medido, cores, fontes, espaçamento.
  - **Deep:** lê código, arquivos e JavaScript, "para uso privado".
- O README avisa que Clean room **é uma regra da ferramenta, não um sandbox**: o agente continua agindo como você no computador.
- Tudo também existe como CLI e MCP: `craft-anything-cli rebuild https://exemplo.com "Recria este site"` ou `craft-anything-cli mcp` para outro agente usar.
- Roda o seu `claude` sem modificação, com o seu login. Há um "managed tier" planejado (modelo pago por eles). [INCERTO] Não há menção a telemetria no README.

## Quando usar

- **Migração de site legado de cliente**, quando o cliente é dono do site mas não tem o código, ou o código está num construtor fechado: Clean room recria o layout na stack da Async (Next.js), e o Check mostra a diferença em 3 larguras.
- Entender como uma página ou app que você tem direito de examinar foi montado ("Just look inside", sem construir nada).
- Ponto de partida para um protótipo a partir de screenshots seus.

## Quando não usar

- Para clonar site, app, jogo ou marca de concorrente ou de terceiro. Recriar layout, estilo e comportamento de outro produto pode violar direito autoral, marca e termos de uso, mesmo em Clean room. A ferramenta só instrui o agente a não copiar logo, foto e texto; não protege juridicamente.
- Modo Deep em software que você não tem direito de examinar.
- Quando o código-fonte existe: migrar o código é mais barato e fiel.
- Como substituto do design system: o resultado copia o visual antigo, não aplica a marca nova.

## Como usar bem

1. Peça **autorização escrita** do cliente dono do site antes de rodar.
2. Use o **app assinado** (`.dmg` notarizado) e confira a assinatura com `spctl`/`codesign`, como o README ensina.
3. Rode `craft-anything-cli doctor` para checar Claude Code e motores.
4. Deixe em **Clean room**. Projeto numa pasta própria (`Documents/Craft Anything`), nunca dentro de um repositório com segredo.
5. Peça a stack explícita: "Recria este site em Next.js com Tailwind".
6. Quando ele pedir para rodar `npm`, aprove **caso a caso**, não "always allow". Se puder, `npm install --ignore-scripts`.
7. Trate o resultado como rascunho: passe pela [[skill-ui]]/Impeccable para aplicar o design system e revise acessibilidade antes de entregar.

## Riscos e custos

- **Jurídico** é o maior risco: está na regra de uso, não no software.
- **Supply chain:** o projeto gerado instala dependências que rodam código na sua máquina.
- **Alfa com release a cada poucos dias:** espere quebra e fixe a versão.
- **Tokens:** o ciclo Build → Check → refinamento gasta sessões de Claude Code inteiras.
- Hype: 33 mil estrelas em duas semanas pedem cautela antes de confiar em afirmações de "clone em segundos" feitas por terceiros.

## Ver também

- [[categoria-ferramentas-de-agentes]] · [[skill-ui]] · [[impeccable]] · [[catalogo-do-radar]]

## Fontes

- [README, SECURITY.md e docs](https://github.com/storytold/craft-anything) (`STATUS.md`, `claude-code.md`) e API do GitHub (licença, estrelas, forks, contribuidores, releases). Lidos em 2026-11-15.
- [Matéria da PBX Science](https://pbxscience.com/?p=24951) sobre o lançamento, usada só para contexto.
