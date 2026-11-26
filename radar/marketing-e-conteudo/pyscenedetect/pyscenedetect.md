---
titulo: "PySceneDetect — candidatos a corte de cena"
resumo: "Manter FFmpeg no fluxo atual. PySceneDetect achou o corte de controle, mas a configuração Content também marcou os dois trechos isolados do vid09."
tipo: referencia
dominio: radar
tags: [radar/marketing-e-conteudo]
status: ativo
atualizado: 2026-11-26
radar: evitar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Reavaliar se o catálogo precisar segmentar vídeos já montados e o FFmpeg perder cortes em um conjunto anotado."
quando_nao_usar: "Para sincronizar fala e imagem, validar cobertura EF01 ou trocar o detector do Editor com base em dois trechos."
pre_requisito: "Conjunto de cortes reais anotados, incluindo câmera em movimento e tela."
---

# PySceneDetect

> **Radar: evitar a troca agora.** O FFmpeg que já existe encontrou o corte de controle. Nenhum detector visual explica se a fala combina com a imagem.

## O que é

Biblioteca e CLI da comunidade Breakthrough para separar vídeo em planos. ContentDetector compara mudanças de pixels em HSV. AdaptiveDetector compara o salto com a vizinhança, o que pode reduzir disparos em movimento contínuo. O Editor já extrai `scene_score` do FFmpeg e aplica limiar e duração mínima. O ensaio usou o mesmo tipo de pontuação com `select='gt(scene,0.30)'` e 0,40.

## Quando usar

- Reavaliar o AdaptiveDetector quando houver um lote de vídeos com cortes marcados e falhas concretas do FFmpeg. Medir precisão e cortes perdidos com tolerância de um quadro.

## Quando não usar

- Para saber se a mudança de tela é um corte editorial, se a pessoa em quadro está falando ou se a fala veio de outro instante. São análises distintas.

## Como usar

Teste local em Apple M4, 16 GB, macOS 27.2.1, Python 3.12, PySceneDetect 0.7.3 e OpenCV Headless 5.1.0.95. Separei proxies de 5 s do gancho 2B1E (a partir de 76 s) e da ponte 3633 (a partir de 0 s), ambos com 540 px de largura. O vídeo do gancho termina antes da faixa de áudio. O controle juntou 1,5 s de cada proxy, com corte conhecido em 1,500 s.

| Entrada | Content, limiar 27 | Adaptive, limiar 3 | FFmpeg 0,30 | FFmpeg 0,40 |
|---|---|---|---|---|
| 2B1E | 1,902 s no proxy, 77,902 s no bruto | — | — | — |
| 3633 | 0,625 s | — | — | — |
| Controle concatenado | 1,500 s | 1,500 s | 1,500 s | — |

PySceneDetect usou distância mínima de 15 quadros. Os limiares têm escalas diferentes. As duas marcações do Content são candidatos visuais, sem rótulo manual de corte. FFmpeg 0,30 e Adaptive concordaram nas três entradas. FFmpeg 0,40 perdeu o controle. O teste não estabelece taxa de erros para o lote.

O Whisper atual gera tempos de palavras nos mesmos recortes. Nenhuma marcação desta tabela mexe nesses tempos, no texto ou no áudio que a EDL associa à imagem. A decisão de fluxo é conservar a detecção atual e tratar EF01 na EDL e na revisão audiovisual.

## Riscos e custos

- Licença BSD 3-Clause, compatível com uso comercial com os avisos de licença. Python e OpenCV são dependências separadas.
- Venv headless funcionou sem conta e ficou em **94 MiB no disco**. Os dois maiores wheels baixados pelo `uv` foram OpenCV (24,6 MiB) e NumPy (5,3 MiB), além de quatro pacotes menores. Nenhum modelo baixado.

## Cruzamento com a pesquisa de 2026-11-26

O `relatorio_edicao_video_ia` põe o PySceneDetect entre as "ferramentas complementares" ("detecta mudanças de planos; menos útil em plano fixo", prioridade Alta) e, na tabela final, com ação **"Testar"**; a arquitetura sugerida usa "FFmpeg + Whisper + SceneDetect" no pré-processamento.

- **Confere:** `Breakthrough/PySceneDetect`, BSD-3-Clause; detectores de mudança de plano. Dados via `gh api` em 2026-11-26: 5,7 mil estrelas, ~63 contribuidores, última release **v0.7.3 (2026-11-08)**, a mesma testada aqui.
- **"Menos útil em plano fixo":** confere com o ensaio (o Content marcou candidatos falsos nos trechos isolados do vid09).
- **Não confere com o vault:** "Testar" com prioridade Alta. O teste já foi feito e o FFmpeg (`scene` 0,30) achou o mesmo corte de controle. A pesquisa não sabia do ensaio nem que o [[ffmpeg]] já está adotado no Editor.
- **Não muda o anel.** Continua **evitar** a troca, com o mesmo gatilho de reavaliação (conjunto de cortes anotados em que o FFmpeg falhe). O [[auto-editor]], citado junto como "sobreposição com FFmpeg", também ficou em evitar.

## Ver também

- [[whisperx]] · [[ffmpeg]] · [[auto-editor]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [Breakthrough/PySceneDetect e licença BSD 3-Clause](https://github.com/Breakthrough/PySceneDetect/blob/main/LICENSE) · 2026-11-19
- [Documentação oficial dos detectores](https://www.scenedetect.com/docs/latest/api/detectors.html) · 2026-11-19
- [Instalação headless oficial](https://www.scenedetect.com/download/) · 2026-11-19
- [Filtros select e showinfo do FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#select_002c-aselect) · 2026-11-19
