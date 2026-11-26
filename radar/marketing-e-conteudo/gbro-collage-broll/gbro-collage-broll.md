---
titulo: "gbro-collage-broll (Collage B-roll) — B-roll de colagem de papel gerado por IA, com três portões de aprovação"
resumo: "Skill MIT de um autor só que transforma uma frase da narração num clipe de 5 s de colagem animada, gerando a imagem no Codex e o vídeo no Gemini (pago por segundo). Publicada num único dia em julho, sem atualização, e o modelo padrão do script foi desligado em 2026-10-22. Evitar; se precisar de colagem, a irmã gbro-collage-info faz em HyperFrames, sem modelo de imagem."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, skills, ia-generativa]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: marketing-e-conteudo
natureza: skill
quando_usar: "Não usar. Reavaliar só se o autor atualizar o modelo padrão (gemini-omni-1.2-flash ou sucessor) e a skill funcionar fora do Codex, e houver um avulso de tech aprovado que precise de B-roll ilustrativo que nem o FilmCraft nem o Remotion resolvem."
quando_nao_usar: "Hoje, em qualquer projeto: o modelo padrão (gemini-omni-flash-preview) foi desligado, a etapa de imagem exige a ferramenta image_gen do Codex e o projeto não recebe commit desde 2026-07-15. Nunca para números exatos, interface fiel ou material confidencial (vai para API do Google)."
pre_requisito: "Nenhum (evitar). Para reavaliar: chave GEMINI_API_KEY com limite de gasto, Codex, Python 3.10+, FFmpeg."
---

# gbro-collage-broll (Collage B-roll)

> **Radar: ⛔ evitar.** Os portões de aprovação são uma boa ideia, mas a skill está parada desde julho, depende do Codex para a imagem e chama por padrão um modelo que já foi desligado.

## O que é

`pyang5166/gbro-collage-broll`, skill em chinês e inglês: dá uma frase de ~5 s da narração e recebe um clipe de **colagem editorial de papel com meio-tom** "montando do vazio", para pôr por baixo da fala. Padrão: 9:16, 5 s, 720×1280, 24 fps, sem áudio. Fluxo em **três portões**: (1) metáfora visual só em texto; (2) still colorido + folha de contato, gerados pela ferramenta `image_gen` do **Codex**; (3) vídeo de primeiro e último quadro pelo **Gemini** (`gemini-omni-flash-preview` por padrão), com QA de quadros.

Dados verificados em 2026-11-26: 2.038 estrelas, 180 forks, **1 contribuidor**, **3 commits, todos em 2026-07-15** (o dia da publicação), sem release, 4 issues abertas. Licença MIT.

**"Collage B-roll" ou "Collage Info"?** São **dois projetos diferentes do mesmo autor**, não dois nomes do mesmo:

- `gbro-collage-broll` (este): B-roll **gerado por modelo** (Codex + Gemini), pago por uso.
- `gbro-collage-info`: animações informativas no mesmo estilo de colagem, a partir do roteiro da narração, **renderizadas em HyperFrames com HTML/CSS/GSAP, sem modelo de imagem**, 1080×1920 com efeitos sonoros (Mixkit). MIT, 58 estrelas, 6 forks, publicado em 2026-08-01 e sem atualização depois; fixa `hyperframes@0.7.56` (a atual é 0.9.99); exige Node 22+, Chrome e FFmpeg.

O relatório usa os dois nomes corretamente na seção 03, mas a tabela de resumo chama o item só de "Collage B-roll". A ficha cobre o B-roll; o Collage Info fica registrado aqui e na nota [[motores-de-video-por-codigo]].

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Ferramentas audiovisuais com IA") | Confere? | Valor verificado |
| --- | --- | --- |
| Projeto `gbro-collage-broll`, MIT | Confere | `gh api` e README. |
| Três aprovações: metáfora, imagem estática, vídeo | Confere | README ("三闸门审批"). |
| 5 s, vertical 720×1280, 24 fps, sem áudio | Confere | README. |
| Gemini API, SDK `google-genai`, Python 3.10+, FFmpeg/FFprobe | Confere | README e `scripts/generate_video.py` (Interactions API do `google-genai`). |
| Fluxo original depende da ferramenta de imagem do Codex; Claude Code exige adaptação | Confere | README: "Gate 2 静帧生成依赖内置 `image_gen` 工具" (ambiente Codex). |
| `gemini-omni-flash-preview` desativado em 22/10/2026; substituto `gemini-omni-1.2-flash` | Confere | Página de descontinuações da Gemini API. O `generate_video.py` **ainda tem o modelo velho como padrão**. Atenção também: `gemini-omni-1.1-flash` desliga em 2026-12-03. |
| Vídeo 720p US$ 0,07/s; 1080p US$ 0,104/s | Confere | Página de preços da Gemini API para `gemini-omni-1.2-flash` (720p ≈ US$ 0,07/s, 5.792 tokens/s; 1080p US$ 0,104/s com upsampling). |
| Imagem 1K US$ 0,0336 e "US$ 0,3836 por tentativa" | **Não se aplica ao fluxo original** | A imagem do portão 2 sai do `image_gen` do Codex, não da Gemini; o custo real da imagem é o da assinatura ou API do Codex. O vídeo de 5 s em 720p custa ≈ US$ 0,35 por tentativa. O preço de imagem citado não conferi ([INCERTO]). |
| "Collage Info, do mesmo desenvolvedor, usa HyperFrames" | Confere | `pyang5166/gbro-collage-info`. |
| Variante de terceiros com MCP MaxFusion | [PROVÁVEL] | Existe `holy-templar/vox-animated-ad-mcp` ("Claude + MaxFusion AI MCP (Google Omni)"); não confirmei que é derivada desta skill. |
| Veredito "testar como complemento" | Não confere com o vault | Projeto parado, modelo padrão desligado, imagem presa ao Codex e nenhum formato do 05-Editor usa B-roll ilustrativo. O próprio plano do 05-Editor já dizia "Evitar por ora". |

## Quando usar

- Não usar. A ideia aproveitável é o **método**: aprovar a metáfora em texto e o still antes de pagar pelo vídeo. Vale para qualquer geração paga.

## Quando não usar

- Em qualquer projeto atual (motivos no frontmatter).
- Para dado exato, interface fiel ou material confidencial: tudo passa por API do Google.

## Como usar

1. Não instalar. Se um dia reavaliar: conferir se o padrão do `generate_video.py` mudou, rodar com limite de gasto na chave e nunca colocar a `GEMINI_API_KEY` em prompt ou arquivo versionado.

## Riscos e custos

- **Abandono provável:** um autor, um dia de commits.
- **Modelo padrão desligado:** quebra sem mexer no script.
- **Custo por tentativa** (≈ US$ 0,35 por 5 s em 720p, sem contar a imagem e os tokens do agente) e risco de lote caro sem os portões.
- Dado enviado ao Google.

## Ver também

- [[hyperframes]] · [[vox-style-video-skill]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/pyang5166/gbro-collage-broll](https://github.com/pyang5166/gbro-collage-broll): `gh api` (estrelas, commits, contribuidores), README e `scripts/generate_video.py` (lidos em 2026-11-26)
- [github.com/pyang5166/gbro-collage-info](https://github.com/pyang5166/gbro-collage-info): `gh api` e README (lidos em 2026-11-26)
- [Gemini API: descontinuações](https://aistudio.google.com/docs/deprecations) e [preços](https://aistudio.google.com/docs/pricing) (lidos em 2026-11-26)
- `05-Editor/historico/PLANO.md`: veredito original "Evitar por ora" (lido em 2026-11-26)
- Relatório "Ferramentas audiovisuais com IA" de 2026-11-26, seção 03 (consolidação sem teste)
