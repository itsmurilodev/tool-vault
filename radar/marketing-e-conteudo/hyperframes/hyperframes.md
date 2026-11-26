---
titulo: "HyperFrames (HeyGen) — vídeo a partir de HTML, feito para agentes"
resumo: "Framework Apache-2.0 da HeyGen que transforma HTML/CSS/animação em MP4 determinístico, com skills para Claude Code. Plugin instalado desde 2026-11-10, mas fora dos fluxos do 05-Editor: concorre com o Remotion, que já é o motor. Avaliar só para avulso com motion graphics."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, skills]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Vídeo avulso explicativo ou de tech com motion graphics que o Remotion e o FilmCraft não resolvem bem; nesse caso, um design.md na raiz do projeto passa a valer (o HyperFrames lê frame.md/design.md)."
quando_nao_usar: "Vlog de rotina e POV (corte seco, só tipografia); como segundo motor ao lado do Remotion; skills reverse-any-video e style-sampling, que são pagas (Pro) e enviam uso à HeyGen."
pre_requisito: "Um vídeo avulso aprovado que precise de motion graphics, e a decisão de usar HyperFrames em vez do Remotion para esse papel."
---

# HyperFrames

> **Radar: ⏳ avaliar.** É uma boa ferramenta, mas hoje somaria um segundo motor de render sem dor que o justifique.

## O que é

`heygen-com/hyperframes`, Apache-2.0, ~84 mil estrelas, mais de 100 contribuidores, commit em 2026-11-14 (verificado via `gh api`). Escreve o vídeo em HTML e renderiza em MP4 determinístico, com CLI (`npx hyperframes`), app desktop gratuito e skills para agentes. No Mac do Murilo: plugin `hyperframes@hyperframes` 0.9.28, instalado em 2026-11-10 e não usado desde que o Remotion virou o motor do 05-Editor.

Útil de verdade para o 05-Editor: `npx hyperframes measure` (cortes, eventos, faixas de quadros em volta de cada corte, sincronia boca × voz), que mede um vídeo sem precisar adotar o motor. O `scripts/previa_corte.py` do 05-Editor cobre a revisão de cortes sem ele.

## Quando usar

- Avulso de tech ou IA com animação de interface, contador, diagrama: gerar o motion e montar no FilmCraft.

## Quando não usar

- Vlog de rotina e POV: o formato é corte seco com tipografia, já resolvido no FilmCraft e no Remotion.
- `reverse-any-video` e `style-sampling`: recursos Pro (pagos); copiar vídeo de terceiro também esbarra em direito de imagem.

## Como usar

1. Num vídeo avulso aprovado, propor como TESTE no briefing, com o motivo.
2. Desligar a telemetria antes: `npx hyperframes telemetry disable`.

## Riscos e custos

- **Telemetria ligada por padrão** (anônima até fazer login), e cada skill manda um "usage beacon" com o nome dela, ligado à conta quando logado.
- Node 22+ e Chrome; o plano Pro do Studio cobra pelos modelos da HeyGen.
- Dois motores (Remotion + HyperFrames) duplicam presets e tipografia.

## Cruzamento com a pesquisa de 2026-11-26

Quatro relatórios (HyperFrames e agentes, Video as Code, ferramentas audiovisuais, edição de vídeo) analisam o HyperFrames. **Três mandam começar por ele** ("adotar como fundação", "testar HyperFrames primeiro", "HyperFrames é o primeiro piloto; Remotion é referência") e um manda começar pelo Remotion. **Os três primeiros contradizem o vault:** o Remotion já está em `adotar` com uso real no Fluxo 1 (V01, V02, V04, V06) e o próprio plano do 05-Editor (`historico/PLANO.md`) registra que o HyperFrames era o motor previsto e foi trocado pelo Remotion na prática. Os relatórios partem do zero, como se não houvesse motor escolhido, e miram demos de SaaS, catálogo e explicativos, que não são os formatos do 05-Editor hoje (POV, vlog de rotina e texto sobre clipe, com imagem real e corte seco). O relatório de edição de vídeo é o único coerente com o vault ("começar com Remotion, testar HyperFrames em paralelo e escolher um único motor").

**O anel continua `avaliar`.** Nenhum relatório traz evidência nova (benchmark, teste, dor no 05-Editor); todos se declaram consolidação de pesquisa anterior, sem teste.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Valor verificado (fonte, 2026-11-26) |
| --- | --- | --- |
| Versão 0.9.98 (relatório de edição) / 0.9.99 (relatório HyperFrames) | Confere, as duas | v0.9.98 saiu às 07:08 UTC e a v0.9.99 às 13:07 UTC do mesmo dia (`gh api .../releases`); npm `hyperframes` = 0.9.99. São ~5 releases por dia: fixar versão é obrigatório. |
| Licença "Apache-2.0 (núcleo)" | Corrigido em parte | O repositório inteiro é Apache-2.0 (`LICENSE`, SPDX `Apache-2.0`), não só um "núcleo". O que é pago não é outra licença do código: é o plano **Pro do HyperFrames Studio, US$ 25/mês** (modelos de vídeo, imagem, voz e música e 25 mil créditos/mês, segundo o README) e o render na nuvem. As skills `reverse-any-video` e `style-sampling` seguem marcadas como Pro (ver acima). |
| "Studio Pro US$ 25/mês, opcional" | Confere | README do repositório. |
| Instalação `claude plugin marketplace add heygen-com/hyperframes` + `claude plugin install hyperframes@hyperframes` | Confere | README, seção de instalação. Também `npx skills add heygen-com/hyperframes`. |
| Comandos `doctor`, `skills update`, `init`, `check`, `preview`, `render`, `render --docker` | Confere | `docs/packages/cli.mdx`. |
| Node 22+ e FFmpeg | Confere | README ("Requirements: Node.js 22+ and FFmpeg"). |
| "MCP oficial hospedado em beta, ligado à conta HeyGen" | Confere | README: conector "HyperFrames by HeyGen" (beta) no diretório de conectores do Claude. É serviço da HeyGen, não o motor local. |
| Pacote `@hyperframes/producer` | Confere | `packages/producer` no repositório. |
| Estrelas e contribuidores (a ficha dizia ~84 mil e 100+) | Atualizado | 90.653 estrelas, 8.446 forks, 156 contribuidores (contagem com anônimos), push em 2026-11-26. |
| Issues de áudio variável, truncamento e falha de render | [INCERTO] | Não reli as issues citadas. |

**Situação local:** o plugin instalado continua na **0.9.28** (instalado em 2026-11-10, `~/.claude/plugins/installed_plugins.json`), cerca de 70 releases atrás da atual. Se o gatilho aparecer, atualizar antes de testar; não usar a 0.9.28 como referência de comportamento.

**Ecossistema citado nos relatórios** (fichas próprias): [[vox-style-video-skill]] e [[gbro-collage-broll]] rodam sobre o HyperFrames; [[gsap]] é o adaptador de animação padrão nos exemplos do README. Comparação entre motores em [[motores-de-video-por-codigo]].

## Ver também

- [[remotion]] · [[raea]] · [[motores-de-video-por-codigo]] · [[gsap]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): README, `docs/packages/cli.mdx` (measure), `docs/faq.mdx` (telemetria), `skills/*/SKILL.md` (lidos em 2026-11-14 no plugin instalado)
- [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): `gh api` (estrelas, releases, contribuidores), `LICENSE`, README (instalação, requisitos, Pro US$ 25/mês, conector MCP beta) e `docs/packages/cli.mdx` (lidos em 2026-11-26)
- `~/.claude/plugins/installed_plugins.json`: versão instalada 0.9.28 (lido em 2026-11-26)
- Relatórios de pesquisa de 2026-11-26: "Relatório HyperFrames e agentes", "Video as Code", "Ferramentas audiovisuais com IA", "Edição de vídeo com IA" (consolidação, sem teste)
