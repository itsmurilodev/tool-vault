---
titulo: "FFmpeg + FFprobe — processamento e inspeção de áudio e vídeo"
resumo: "Camada determinística do 05-Editor desde o primeiro commit (ingestão, folhas de contato, WAV 16 kHz, loudness, cortes, cor, blur por região). Adotar. Versão estável atual é 9.1 (20/11/2026); o Mac roda 8.1.2, build GPL v3 sem drawtext/libass."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, audio]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Toda operação objetiva e repetível de mídia: metadados (ffprobe JSON), extração de áudio e quadros, folha de contato, loudness (ebur128/loudnorm), silencedetect/blackdetect/freezedetect, conversão, corte e encode. No 05-Editor, pelos scripts que já existem (ingerir.sh, preparar_trechos.py, finalizar.sh, verificar_qualidade.py)."
quando_nao_usar: "Decisão narrativa ou estética; texto e motion na imagem (o build do Mac não tem drawtext nem libass: texto vai pelo Remotion); silêncio de energia como único critério de corte (o Editor usa VAD Silero); processar arquivo de terceiro não confiável sem isolamento e limites."
pre_requisito: "Homebrew `ffmpeg` (traz ffprobe). Antes de subir de versão maior (8.1 → 9.x), rodar os scripts do Editor num lote já aprovado e comparar saídas."
---

# FFmpeg + FFprobe

> **Radar: ✅ adotar.** Já é a base do Fluxo 1 do 05-Editor. A pesquisa acerta no papel (infraestrutura determinística, sem gastar token em conversão), mas não sabia que ele já estava em uso nem qual build o Mac tem.

## O que é

Projeto FFmpeg (ffmpeg.org): bibliotecas `libavcodec`, `libavformat`, `libavfilter` etc. e as CLIs `ffmpeg` (processa), `ffprobe` (inspeciona, com saída JSON) e `ffplay`. O GitHub `FFmpeg/FFmpeg` é espelho do git oficial: 68,3 mil estrelas, ~2.844 contribuidores (contagem com anônimos), push em 2026-11-26, licença aparece como `NOASSERTION` porque o projeto é LGPL/GPL conforme a compilação (verificado via `gh api` em 2026-11-26).

- **Versões estáveis (ffmpeg.org/download.html, lido em 2026-11-26):** 9.1 "Gauss" em 2026-11-20 (a mais nova), 9.0.2 em 2026-09-18, 8.1.3 é a última da linha 8.1. A fórmula do Homebrew já está em 9.1.
- **No Mac do Murilo:** `/opt/homebrew/Cellar/ffmpeg/8.1.2_1`. O guia do Editor (`guias/edicao-ia.md`, conferido em 2026-11-14) diz "8.1".
- **Build do Homebrew (string de configuração da `libavutil` instalada):** `--enable-gpl --enable-version3` com x264, x265, SVT-AV1, dav1d, libvpx, opus, mp3lame, libvmaf, VideoToolbox. Ou seja, **GPL v3**. Não tem `--enable-libfreetype` nem `--enable-libass`: confirma o que a ficha [[remotion]] já registrava (sem `drawtext`, sem legenda queimada por libass).

### Uso real no 05-Editor

Em uso desde o estado inicial do projeto (commit de 2026-11-11), em vídeos já publicados:

- `scripts/ingerir.sh`: `ffprobe` para hora de gravação (`com.apple.quicktime.creationdate`), duração, resolução e fps; `ffmpeg` para folha de contato (`fps=1/3,scale=200:-2,tile=6x8`), WAV mono 16 kHz alinhado ao relógio do bruto (`aresample=16000:async=1:first_pts=0`) e LUFS (`ebur128`).
- `preparar_trechos.py` (cortes, cor HLG → BT.709, `gblur` por região), `finalizar.sh` (áudio e união com o vídeo do Remotion), `nivelar_audio.py`, `verificar_qualidade.py` (bitrate, loudness, timbre por banda), `validar_corte.py`, `previa_corte.py`.
- Filtros citados no guia: `silencedetect`, `ebur128`, `loudnorm`, `afftdn`, `blackdetect`, `signalstats`. A ficha [[pyscenedetect]] mostrou que o `scene` do FFmpeg (0,30) basta para o corte de controle.

## Quando usar

- Qualquer checagem objetiva antes da revisão humana: duração, resolução, streams, loudness, tela preta, quadro congelado (`freezedetect` ainda não está nos scripts; é ideia barata se aparecer quadro congelado em render).
- Pré-processar antes de mandar algo a um modelo: extrair áudio para o whisper.cpp, quadros para revisão visual.

## Quando não usar

- Texto, título e legenda na imagem: Remotion (o build não tem `drawtext`/libass). Compilar um FFmpeg próprio só por isso soma manutenção sem dor.
- Silêncio como prova de pausa: em lugar com ruído o `silencedetect` −40 dB não vê a pausa (V05); o Editor usa o VAD Silero do whisper.cpp (`pausas.py`).
- Decisão de corte narrativo: é do agente/humano, com a EDL.

## Como usar

1. Seguir `05-Editor/guias/edicao-ia.md` e `scripts/README.md`; não criar comando novo se um script já faz.
2. Atualização: o Homebrew vai saltar de 8.1.2 para 9.1 no próximo `brew upgrade`. Antes, fixar o lote de referência, rodar `ingerir.sh` + `verificar_qualidade.py arquivo/voz` e comparar números (LUFS, bitrate, tempos). Mudança de versão maior pode mudar filtros e padrões de encoder. Não testei a 9.1.
3. Para agente: preferir `ffprobe -v error -show_format -show_streams -of json` (saída estável) a raspar o texto do `ffmpeg -i`.

## Riscos e custos

- **Licença:** grátis. Uso interno do binário GPL não traz obrigação. Se um dia a Async **distribuir** FFmpeg dentro de um produto (app, imagem Docker entregue a cliente), vale a regra da página legal: LGPL 2.1+ por padrão, GPL se partes GPL entrarem, nada de licença proprietária "nem pagando". Um SaaS que só roda no servidor não distribui o binário, mas a análise é caso a caso (não é parecer jurídico).
- **Segurança:** decodificar arquivo de terceiro é superfície de ataque histórica (página de segurança do projeto lista correções a cada release). Num SaaS, rodar em worker isolado com limite de CPU, RAM, duração e tamanho, e manter a versão em dia.
- **Manutenção:** quase zero hoje; o custo real é a validação antes de subir de versão maior.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação da pesquisa | Confere? | Fonte |
| --- | --- | --- |
| Versões 9.0.2 (guia de 28/10) e 9.1 (pesquisa) | **Confere.** 9.1 saiu em 2026-11-20; 9.0.2 em 2026-09-18. Mas o Mac roda 8.1.2, não 9.x. | ffmpeg.org/download.html |
| "LGPL por padrão, com condições GPL conforme compilação" | Confere. O build do Homebrew é GPL v3 (`--enable-gpl --enable-version3`). | ffmpeg.org/legal.html; string de configuração local |
| Comando `brew install ffmpeg ffprobe` | **Errado** (ou texto colado na conversão): não existe fórmula `ffprobe` (API do Homebrew devolve 404); o ffprobe vem dentro de `ffmpeg`. | formulae.brew.sh |
| Filtros `silencedetect`, `ebur128`, `loudnorm`, `blackdetect`, `freezedetect`, `cropdetect`, `select/tile` | Todos existem. No Editor já aparecem `silencedetect`, `ebur128`, `loudnorm`, `blackdetect` e `tile`; `freezedetect` e `cropdetect`, não. | ffmpeg-filters.html; código do 05-Editor |
| "Silêncio não equivale a erro de fala" | Confere com a experiência do Editor (VAD no lugar de limiar). | `formatos/vlog-rotina/GUIA.md` |
| "Não foi identificado MCP oficial" | Não procurei MCP; irrelevante: o Editor chama a CLI. [INCERTO] | — |
| Recomendação "Adotar" | Confere, e com evidência de uso real que a pesquisa não tinha. | 05-Editor |

## Ver também

- [[remotion]] · [[whisper-cpp]] · [[pyscenedetect]] · [[auto-editor]] · [[yt-dlp]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [ffmpeg.org/download.html](https://ffmpeg.org/download.html): releases 9.1, 9.0.2, 8.1.3 (lido em 2026-11-26)
- [ffmpeg.org/legal.html](https://ffmpeg.org/legal.html): licença LGPL/GPL (2026-11-26)
- [ffmpeg.org/security.html](https://ffmpeg.org/security.html) (2026-11-26)
- [ffmpeg-filters](https://ffmpeg.org/ffmpeg-filters.html) · [ffprobe](https://ffmpeg.org/ffprobe.html) (2026-11-26)
- [github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg): espelho, estrelas e tags `n9.1`, `n9.0.2`, `n8.1.3` via `gh api` (2026-11-26)
- [formulae.brew.sh/api/formula/ffmpeg.json](https://formulae.brew.sh/api/formula/ffmpeg.json): fórmula 9.1, GPL-3.0-or-later (2026-11-26)
- Local: `/opt/homebrew/Cellar/ffmpeg/8.1.2_1` e `05-Editor/scripts/*.sh|*.py`, `guias/edicao-ia.md` (lidos em 2026-11-26)
