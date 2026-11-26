---
titulo: "Claude Animation Base — kit para animar personagem com aparência pintada à mão (p5.js + p5.brush)"
resumo: "Kit MIT de John Heibel com o personagem Clawd (31 emoções, 15 chapéus, 5 vistas), um guia para o modelo e um renderizador headless. Código livre, mas o Clawd é da Anthropic: para conteúdo próprio, só trocando o personagem. Sem demanda de mascote hoje. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, animacao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Surgir a decisão de ter um mascote próprio da Async ou do OpenBot para vídeo (estados como pensando, executando, sucesso, erro) e um avulso aprovado com esse personagem: usar o kit como base técnica e o ANIMATION_GUIDE.md como método, com personagem original no lugar do Clawd."
quando_nao_usar: "Com o Clawd em qualquer vídeo publicado da Async ou do Murilo (personagem da Anthropic, sem licença); mascote interativo dentro de app (Rive ou Lottie servem melhor); motion graphics corporativo, vlog, POV; máquina sem GPU dedicada se usar os preenchimentos de aquarela (segundos por quadro)."
pre_requisito: "Personagem original desenhado e aprovado; Node.js, Google Chrome e FFmpeg; de preferência GPU dedicada."
---

# Claude Animation Base

> **Radar: ⏳ avaliar.** Kit simpático e bem documentado, mas o personagem que vem nele não é seu e não há mascote da Async para animar.

## O que é

`JohnHeibel/ClaudeAnimationBase`, de John Heibel: kit inicial (código, instruções e assets) para animar um personagem com aparência pintada à mão em **p5.js + p5.brush**, com o **Clawd** (o pequeno personagem laranja do Claude). Nasceu do código do clipe "I'm Upping My P(doom)" do autor. Não é plugin: o agente trabalha no repositório, lê o `ANIMATION_GUIDE.md` (regras, fluxo, API, timing e princípios de animação de personagem), faz storyboard, constrói plano a plano, gera folhas de contato para conferir e escreve `out/video.mp4`. O renderizador (`render.mjs`) usa `puppeteer-core` com Chrome e FFmpeg.

Dados verificados em 2026-11-26: 3.270 estrelas, 319 forks, 2 contribuidores, 15 commits, criado em 2026-09-23, **último push em 2026-09-24**, sem release. Licença MIT (copyright John Heibel). Dependências: `p5` ^2.3.3, `p5.brush` ^2.2.3, `puppeteer-core` ^25.11.0.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Ferramentas audiovisuais com IA") | Confere? | Valor verificado |
| --- | --- | --- |
| Autor John Heibel; p5.js, p5.brush, JavaScript, Chrome/Puppeteer, FFmpeg | Confere | README e `package.json`. |
| O agente trabalha no repositório e consulta o `ANIMATION_GUIDE.md` | Confere | README. |
| Clawd com 31 emoções, 15 chapéus, 3 acessórios de rosto, 5 vistas | Confere | `ANIMATION_GUIDE.md` (31 emoções; chapéus party, hard, crown, halo, wizard, hood, top, fedora, band, sweatband, beanie, bow, flower, headphones, cat; peças de rosto masq, mask, bowtie) e `src/clawd.js` (vistas front, q, side, qback, back). |
| `npm install` + `node render.mjs --clip --out=out/video.mp4` | Confere | README (renderiza a demo de 11 s). |
| Exemplos com modelo de alto raciocínio | Confere | README: todos os testes com Opus 5.5 em raciocínio xhigh no Claude Code. |
| Render pode ser lento | Confere | README: sem GPU dedicada, os preenchimentos de aquarela levam segundos por quadro; há opções `--soft-gl` e `--gpu-angle`. |
| Código MIT, mas sem direito comercial sobre o Clawd, mascote associado à Anthropic | Confere, com ressalva | O `LICENSE` do kit é MIT e não fala do Clawd. A licença do [[lemo-opuscar]] diz explicitamente que o Clawd, design e nome, é da Anthropic e não é licenciado. O plano do 05-Editor já mandava trocar o personagem em conteúdo monetizado. |
| API HTTP, MCP e Docker não confirmados | Confere | Não existem no repositório. |
| "Manutenção relativamente pequena" | Confere | 2 contribuidores, nada depois de 2026-09-24. |
| Veredito "experimentar se houver demanda de mascote; para app, Rive primeiro" | Confere com o vault | Não há demanda de mascote registrada em `empresa/`. |

## Quando usar

- Quando existir um mascote próprio (Async, OpenBot) e um avulso aprovado que o use: o kit dá a base de pintura, timing e renderização, e o guia ensina o agente a animar com consistência.

## Quando não usar

- Com o Clawd em vídeo publicado.
- Para mascote que vive dentro do app (Rive, com estados interativos) ou animação leve em app (Lottie).
- Nos formatos de rotina do 05-Editor.

## Como usar

1. Desenhar e aprovar o personagem original antes.
2. Clonar numa pasta de teste, `npm install`, rodar a demo para medir o tempo de render na máquina.
3. Pedir ao agente que troque o Clawd pelo personagem novo, seguindo o `ANIMATION_GUIDE.md`.

## Riscos e custos

- **Direito de imagem do personagem:** o Clawd não é licenciado; trocar é obrigatório.
- **Render lento** sem GPU; é mais um pipeline (navegador headless + FFmpeg) fora do Remotion.
- Projeto parado desde setembro; resultado ajustado para Opus 5.5 em raciocínio alto (custo de tokens).

## Ver também

- [[lemo-opuscar]] · [[remotion]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase): `gh api` (estrelas, commits, contribuidores), README, `ANIMATION_GUIDE.md`, `src/clawd.js`, `package.json`, `LICENSE` (lidos em 2026-11-26)
- `LICENSE` do [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar): parágrafo sobre o Clawd (lido em 2026-11-26)
- `05-Editor/historico/PLANO.md`: veredito original (lido em 2026-11-26)
- Relatório "Ferramentas audiovisuais com IA" de 2026-11-26, seção 04 (consolidação sem teste)
