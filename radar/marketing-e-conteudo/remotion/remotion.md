---
titulo: "Remotion — vídeo feito com código React (motor do Fluxo 1 do 05-Editor)"
resumo: "Framework React que renderiza vídeo quadro a quadro. É o motor de render da edição automática do 05-Editor desde 2026-11-10 (V01, V02, V04, V06). Licença própria: grátis para pessoa física e empresa de até 3 funcionários."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Render da edição automática (Fluxo 1) do 05-Editor: trechos cortados + tipografia (presets em remotion/src/estilo.tsx, composição Lote.tsx)."
quando_nao_usar: "Corte e revisão de timeline com o usuário (é o FilmCraft, Fluxo 2); motion graphics ao lado de outro motor (HyperFrames) no mesmo projeto; empresa com mais de 3 funcionários sem licença Company."
pre_requisito: "Node 22+ e o projeto remotion/ do 05-Editor; se a Async Studio passar de 3 funcionários, licença Company."
---

# Remotion

> **Radar: ✅ adotar.** Já está em uso real no 05-Editor; o concorrente direto (HyperFrames) fica em avaliar para não haver dois motores.

## O que é

`remotion-dev/remotion`, 73 mil estrelas, ativo (commit em 2026-11-13). Escreve o vídeo como componentes React e renderiza quadro a quadro com Chrome headless + FFmpeg. Versão em uso no 05-Editor: 4.0.542.

**Licença (lida em `node_modules/remotion/LICENSE.md`, 2026-11-14):** não é open source padrão (o GitHub mostra `NOASSERTION`). Grátis, inclusive para uso comercial, para pessoa física, organização sem fins lucrativos e empresa com até 3 funcionários; acima disso, licença Company paga. A versão 5.0 vai mudar um pouco os termos.

## Quando usar

- Fluxo 1 do 05-Editor: `scripts/finalizar.sh` renderiza a composição `Lote` sobre os trechos preparados.
- Tipografia por código quando o FilmCraft não estiver no fluxo.

## Quando não usar

- Revisão de corte com o usuário: a timeline do FilmCraft (Fluxo 2) é mais rápida para ajustar.
- Junto com o HyperFrames para a mesma função: escolha um motor.

## Como usar

1. Siga `05-Editor/guias/edicao-ia.md` e `05-Editor/scripts/README.md`.

## Riscos e custos

- Licença por tamanho de empresa: rever se a Async Studio crescer.
- O ffmpeg do Mac não tem `drawtext` nem `libass`, por isso todo texto queimado no vídeo passa pelo Remotion (ou pelo FilmCraft).

## Cruzamento com a pesquisa de 2026-11-26

Quatro relatórios citam o Remotion. Só o de edição de vídeo com IA o põe como **primeiro motor** ("começar com Remotion para templates reutilizáveis, testar HyperFrames em paralelo e escolher um único motor"), o que **confere com o vault**. Os outros três o rebaixam a "referência" ou "alternativa a comparar depois" e mandam começar pelo HyperFrames ("HyperFrames é o primeiro piloto; Remotion é referência"; "testar HyperFrames primeiro; comparar Remotion com o mesmo projeto"; "Remotion é a alternativa mais importante a comparar"), e o das 8 ferramentas manda pilotar o raea contra ele. **Essas recomendações contradizem o vault**: o Remotion está em uso real no Fluxo 1 do 05-Editor, com presets (`estilo.tsx`) e composição (`Lote.tsx`) prontos; trocar de motor não resolve dor conhecida. Todos os relatórios concordam com a regra que o vault já segue: **um motor só em produção**.

**O anel continua `adotar`.** Nada novo sobre licença ou preço muda a decisão enquanto a Async Studio tiver até 3 pessoas.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Valor verificado (fonte, 2026-11-26) |
| --- | --- | --- |
| Versão 4.0.547 | Confere | Última release `v4.0.547`, publicada em 2026-11-24 (`gh api .../releases/latest`); npm `remotion` = 4.0.547. O 05-Editor usa **4.0.542** (`remotion/package.json`, versão fixa): 5 patches atrás, sem motivo para atualizar sem dor. |
| Grátis para pessoa física e equipes de até 3 pessoas, inclusive uso comercial | Confere | `LICENSE.md`: Free License para indivíduo, organização sem fins lucrativos e empresa com fins lucrativos de **até 3 funcionários**; a página de preços diz "individuals and companies of up to 3 people". O `LICENSE.md` ainda avisa que a 5.0 vai mudar um pouco os termos (PR #3750, não lido). |
| Creators US$ 25/usuário/mês; Automators US$ 0,01/render com mínimo de US$ 100/mês; Enterprise a partir de US$ 500/mês | Confere | remotion.dev/docs/license/pricing. Automators é cobrado em blocos de 1.000 renders (US$ 10). Para o caso da Async acima de 3 pessoas: render em lote automatizado (o Fluxo 1) cai em **Automators**; uso manual no Studio, em **Creators**. |
| "Para empresas: licença própria, conferir elegibilidade" | Confere | GitHub mostra `NOASSERTION`: não é licença OSI. |
| WebMCP para agentes no Studio | Confere | `packages/docs/docs/agents/webmcp.mdx` e `packages/studio/src/components/WebMcp.tsx` no repositório. |
| `npx skills add remotion-dev/skills` | Confere, com ressalva | `remotion-dev/skills` existe (8.060 estrelas, push 2026-11-24), mas **sem arquivo de licença** (GitHub `license: null`). O 05-Editor já tem a cópia `remotion-best-practices` em `.claude/skills/`. |
| `npx create-video@latest --render-server` | [INCERTO] | Não conferi a opção `--render-server` na documentação. |
| Relatos de travamento de render ligados ao navegador | [INCERTO] | Não reli issues. |
| Estrelas (a ficha dizia 73 mil) | Atualizado | 75.904 estrelas, 6.503 forks, 516 contribuidores (com anônimos), push em 2026-11-26. |

Comparação entre os motores e a decisão vigente: [[motores-de-video-por-codigo]].

## Ver também

- [[hyperframes]] · [[raea]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion) e `LICENSE.md` do pacote 4.0.542 (lidos em 2026-11-14)
- `05-Editor/historico/PLANO.md` (por que o Remotion virou o motor no lugar do HyperFrames)
- [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion): `gh api` (estrelas, release v4.0.547, contribuidores), `LICENSE.md`, docs de WebMCP (lidos em 2026-11-26)
- [remotion.dev/docs/license/pricing](https://www.remotion.dev/docs/license/pricing): Free, Creators, Automators e Enterprise (lido em 2026-11-26)
- `05-Editor/remotion/package.json`: versão 4.0.542 em uso (lido em 2026-11-26)
- Relatórios de pesquisa de 2026-11-26: "Edição de vídeo com IA", "Video as Code", "Relatório HyperFrames e agentes", "Ferramentas audiovisuais com IA", "8 ferramentas" (consolidação, sem teste)
