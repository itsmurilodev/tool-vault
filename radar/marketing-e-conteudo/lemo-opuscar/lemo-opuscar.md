---
titulo: "Lemo-Opuscar — biblioteca de 99 estilos de filme feitos em código, para Claude Code"
resumo: "Biblioteca de estilos (prompt de estilo + filme de demonstração) com render próprio em navegador headless + FFmpeg. Plugin instalado desde 2026-11-10 e nunca usado. Na 2.0 os guias passaram para CC BY-NC 4.0, com permissão extra para filmes próprios e de cliente; embutir num produto exige licença comercial. Avaliar como referência criativa de avulso."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, skills, direcao-de-arte]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: skill
quando_usar: "Avulso aprovado (abertura, lançamento de produto da Async, explicativo de tech) que precise de direção de arte que o FilmCraft e os presets do Remotion não têm: escolher um estilo (ex.: dark-keynote, swiss-motion, briefing-board, ascii-crt) como referência de composição, ritmo e tipografia, e decidir antes se o filme sai pelo render do próprio Lemo ou se o estilo é portado para o Remotion."
quando_nao_usar: "Vlog de rotina, POV e texto sobre clipe (o Fluxo 1 já resolve); vídeo de alto volume ou baixo orçamento (30–60 min de agente por filme); copiar os guias para um produto ou serviço da Async (OpenBot, AsyncHub) sem licença comercial; reaproveitar o Clawd ou as seis narrações excluídas da licença."
pre_requisito: "Um avulso aprovado com briefing de estilo; Node 20+, ffmpeg 7+ e Python 3.11+ (ou uv); saber que o primeiro uso baixa a biblioteca atual (2.x) do branch main para ~/lemo-opuscar."
---

# Lemo-Opuscar

> **Radar: ⏳ avaliar.** É a melhor referência de direção de arte por código que apareceu, mas traz um terceiro pipeline de render e não há avulso que peça isso hoje.

## O que é

`lemomo-ai/lemo-opuscar`, da LemoLab. "Caixa de ferramentas de estilos de filme feitos em código": cada estilo é um `STYLE.md` (prompt de estilo, regras de composição, ritmo, tipografia, câmera e som) mais um filme de demonstração feito inteiro em código pelo Claude, sem modelo de vídeo. O agente dirige, desenha, faz trilha e mixa. Dados verificados em 2026-11-26:

- 21.494 estrelas, 2.770 forks, 10 contribuidores, criado em 2026-09-26, push em 2026-11-26. Release **v2.0.0 em 2026-11-12**. GitHub mostra `NOASSERTION` (licença por arquivo, ver abaixo).
- **99 estilos em 15 categorias** (README do `main`); a versão instalada no Mac, anterior à 2.0, dizia 66. Os estilos citados no relatório existem: `dark-keynote`, `briefing-board`, `blueprint`, `swiss-motion`, `dataviz`, `data-physical`, `ascii-crt`, `whiteboard`, `watercolor`.
- **Tem render próprio:** `core/render/` (Playwright + navegador headless, `mux.sh` com FFmpeg) e voz local Kokoro por padrão. Ou seja, não roda sobre o Remotion nem sobre o HyperFrames: é outro motor.
- Desde 2026-11-23 o copyright é da SecondFirst Pty Ltd ("trading as LemoLab"), Austrália.
- Ajustado para o Claude Opus 5.5 ("outros modelos podem não reproduzir").

**No Mac do Murilo:** plugin `lemo-opuscar@lemolab` instalado em 2026-11-10, no commit `9eb7739` (anterior à 2.0), pelo marketplace `lemolab` (`~/.claude/plugins/installed_plugins.json`). **Nunca foi usado:** a pasta da biblioteca `~/lemo-opuscar` não existe. O plano do 05-Editor marcava "Testar" na camada criativa, que "não foi iniciada".

**Licença (lida em `LICENSE` do `main`, 2026-11-26):**

| Parte | Licença |
| --- | --- |
| Código (`core/`, `tools/`, `styleboard/`, `plugin/`, código dos demos) | MIT |
| Guias: todo `*.md` (inclusive cada `STYLE.md` e o Markdown da skill) e os prompts de imagem | **CC BY-NC 4.0** (não comercial) + permissão extra abaixo |
| Filmes de demonstração, stills e imagens da galeria | CC BY 4.0 (comercial com crédito) |
| **Filmes que você faz com a biblioteca** | Seus, inclusive comerciais, sem crédito |
| Clawd (mascote da Anthropic), seis narrações (Edge TTS e Doubao) e marcas de terceiros | Excluídos de qualquer licença |

A **permissão extra** deixa você e quem trabalha no filme (equipe, terceirizados, o cliente) ler, seguir, copiar e adaptar os guias para fazer filmes próprios e de cliente, inclusive comerciais, e entregá-los nos arquivos do projeto do filme. **Não cobre** compartilhar ou vender os guias, nem colocá-los, inteiros ou adaptados, num produto ou serviço com fim comercial (pago ou não): para isso, licença comercial por e-mail. Versões anteriores à 2.0 mantêm a licença com que foram publicadas (MIT nos guias).

**Armadilha da versão instalada:** o plugin está fixo num commit pré-2.0, mas o `scripts/setup.sh` da skill, no primeiro uso, faz `git clone` do branch **main** em `~/lemo-opuscar` e, nas execuções seguintes, `fetch` + `reset --hard` no main ("match main, whatever happened upstream"). Então o que você usaria de fato é a biblioteca 2.x, com os guias em CC BY-NC 4.0, não a versão MIT antiga.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Ferramentas audiovisuais com IA") | Confere? | Valor verificado |
| --- | --- | --- |
| 99 estilos em 15 categorias (o guia original dizia 66 em 11) | Confere | README do `main` (99/15) e README da cópia instalada (66). As 11 categorias antigas não conferi. |
| Na 2.0: código MIT, guias/prompts CC BY-NC 4.0, demos CC BY 4.0 | Confere | `LICENSE` do `main`. |
| Vídeos próprios comerciais permitidos; redistribuição comercial da biblioteca restrita | Confere | Seções "Films you make", "Additional permission for the docs" e "Commercial licence". |
| "[INCERTO] aplicação a um SaaS" | Resolvido | Pôr os guias, mesmo adaptados, em produto ou serviço com fim comercial exige licença comercial. Usar no OpenBot ou no AsyncHub como recurso do produto: precisa de licença. |
| Node 20+, FFmpeg 7+, Python 3.11+ | Confere | README. |
| Instalação `claude plugin marketplace add lemomo-ai/lemo-opuscar` + `claude plugin install lemo-opuscar@lemolab` | Confere | README e `.claude-plugin/marketplace.json` (`name: lemolab`). |
| 30–60 min de agente por filme | Confere | README ("about 30–60 minutes and a fair amount of tokens"). |
| MCP próprio e API de render não identificados | Confere | Só plugin/skill e scripts locais. |
| "Canvas/WebGL e FFmpeg" | Confere, incompleto | Render em navegador headless via Playwright, mux com FFmpeg, voz Kokoro. |
| Veredito "estudar e adotar como referência criativa" | Parcial | "Referência" sim; "adotar" não: sem uso real e com render próprio. Fica em avaliar. |
| Prioridade alta | Não confere com o vault | Nenhum formato atual do 05-Editor usa motion graphics. |

## Quando usar

- Avulso aprovado que precise de direção de arte forte: abrir o `STYLE.md` do estilo escolhido e usar como referência de composição, ritmo e tipografia.
- Antes de começar, decidir o caminho: render pelo próprio Lemo (mais fiel ao estilo, terceiro motor) ou portar a ideia para um preset do Remotion (um motor só). O segundo é o coerente com o vault.

## Quando não usar

- Formatos de rotina do 05-Editor.
- Volume: cada filme leva meia hora a uma hora de agente.
- Dentro de produto ou serviço da Async sem licença comercial.
- Com o Clawd ou as seis narrações excluídas (nem dentro de um filme completo).

## Como usar

1. Ler o `STYLE.md` do estilo no GitHub antes de qualquer instalação de dependência.
2. Se for rodar: `LEMO_OPUSCAR_HOME` numa pasta de teste, saber que o `setup.sh` vai clonar o main e instalar pacotes Node, navegador headless e Python (e, no tier de voz, Kokoro).
3. Registrar o estilo e a versão (commit) usados no `trabalho/<vídeo>/` do 05-Editor.

## Riscos e custos

- **Licença mudou em duas semanas** (2.0 em 2026-11-12; titularidade transferida em 2026-11-23). Reler o `LICENSE` antes de cada uso comercial.
- **Atualiza sozinho para o main** ao rodar: versão fixa do plugin não protege.
- **Terceiro pipeline de render** (Playwright + FFmpeg), com dependências Python e Node próprias.
- Tokens e tempo altos por filme; resultado ajustado para Opus 5.5.

## Ver também

- [[hyperframes]] · [[remotion]] · [[onetake]] · [[claude-animation-base]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar): `gh api` (estrelas, release v2.0.0, contribuidores), `LICENSE` e README do `main`, `.claude-plugin/marketplace.json`, lista de `styles/` (lidos em 2026-11-26)
- Cópia local do marketplace `~/.claude/plugins/marketplaces/lemolab` (commit `9eb7739`, 2026-11-10): `LICENSE` MIT e README com 66 estilos; `skills/lemo-opuscar/scripts/setup.sh` do plugin instalado (lidos em 2026-11-26, sem executar)
- `~/.claude/plugins/installed_plugins.json` (lido em 2026-11-26)
- `05-Editor/historico/PLANO.md`: veredito original e fase "Camada criativa" não iniciada (lido em 2026-11-26)
- Relatório "Ferramentas audiovisuais com IA" de 2026-11-26, seção 05 (consolidação sem teste)
