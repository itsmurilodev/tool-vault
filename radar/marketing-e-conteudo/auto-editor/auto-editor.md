---
titulo: "Auto-Editor — corte automático de silêncio e de imagem parada, com export para editores"
resumo: "CLI em domínio público (Unlicense), hoje escrita em Nim, que corta pelo volume do áudio ou pelo movimento e exporta para Premiere, Resolve, Final Cut, Shotcut e Kdenlive. Redundante com o corte por VAD do 05-Editor, que já rejeitou limiar de energia. Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, audio]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Reavaliar só se surgir um trabalho de 'primeiro passe' em material longo (aula, live, podcast de cliente) que vá ser finalizado à mão num editor (Premiere/Resolve/Final Cut) e não pelo Fluxo 1, e o export XML do Auto-Editor economizar tempo medido."
quando_nao_usar: "No 05-Editor: o corte de pausa já é feito por VAD Silero (pausas.py, fala.py, previa_corte.py, montar_edl.py) e a regra do formato é medir a pausa pelo VAD, não pelo volume. Também não como 'skill' instalada (npx skills add): seria um segundo método de corte para o agente."
pre_requisito: "Material que não passe pelo Fluxo 1 e um editor de destino definido. Instalar por binário/Homebrew (o PyPI está parado em 29.3.1)."
---

# Auto-Editor

> **Radar: ⛔ evitar.** Ferramenta boa para o que se propõe (o "primeiro passe" de cortar espaço morto), mas o 05-Editor já resolve isso de forma melhor para o material dele.

## O que é

`WyattBlue/auto-editor` (site auto-editor.com). CLI que analisa o vídeo e corta automaticamente: por padrão `--edit audio:threshold=0.04` (volume), também `motion` (pouco movimento), combináveis (`(or audio:0.03 motion:0.06)`), com `--margin` (padrão 0,2 s) e rótulos para acelerar trechos. Exporta para Premiere (`--export premiere`), DaVinci Resolve, Final Cut Pro, Shotcut, Kdenlive, EDL CMX 3600 e clipes avulsos. Dados via `gh api` em 2026-11-26:

- Licença **Unlicense** (domínio público), conferida no `LICENSE`. O README avisa: binários das releases "podem estar sob várias licenças open source", e o app online e o app desktop usam "assets próprios sob licença proprietária separada".
- 6,2 mil estrelas, 779 forks, ~17 contribuidores (um autor principal), criado em 2020-04-30, push em 2026-11-25.
- Release **31.10.0 em 2026-11-23** (Homebrew igual). O código agora é **Nim** (1,3 MB de Nim contra 38 KB de C). O pacote PyPI `auto-editor` está **parado em 29.3.1 (2025-11-04)**: `pip install` entrega versão velha.
- O README agora oferece `npx skills add WyattBlue/auto-editor` (skill para agentes). Não instalar.

## Quando usar

- Primeiro passe em material longo que vai ser terminado à mão num editor de mercado, onde o XML com os cortes economiza horas. Não existe hoje esse trabalho no vault.

## Quando não usar

- **No 05-Editor.** O guia do formato vlog manda medir a pausa pelo VAD (`fala.py`, `previa_corte.py`) "não só pelo `silencedetect`: em lugar com ruído o fundo fica acima de −40 dB e a pausa passa" (V05, 1:40). O Auto-Editor corta por limiar de volume, exatamente o método que o Editor trocou. A ficha [[master-skills]] chegou à mesma conclusão para o corte de silêncio por energia.
- Como substituto da EDL: o Editor decide corte por palavra e por revisão (`montar_edl.py`, `validar_corte.py`), não por volume.

## Como usar

1. Se o gatilho aparecer: instalar a versão fixa pelo Homebrew ou binário (não pelo PyPI), rodar com `--export resolve` (ou o editor do trabalho) e conferir o resultado com `--when-active cut --when-inactive nil` (exporta o que seria cortado) antes de confiar.

## Riscos e custos

- Grátis; código em domínio público. Atenção ao app online/desktop (licença proprietária) e às licenças dos binários (FFmpeg embutido).
- Dependência de uma pessoa (17 contribuidores, autor dominante) e troca de linguagem recente (Python → Nim): a API de linha de comando muda entre versões maiores.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| Repositório `wyattblue/auto-editor` | Confere. | `gh api` |
| "Cortes por critérios objetivos; não entende narrativa" | Confere (áudio, movimento, margens). | README |
| "CLI gratuita" | Confere: Unlicense; app online e desktop têm partes proprietárias (a pesquisa não diz). | README, LICENSE |
| Prioridade "Alta", ação "Testar" | **Discordo:** redundante com o corte por VAD do Editor, que já descartou o limiar de energia. | `formatos/vlog-rotina/GUIA.md`, `scripts/pausas.py` |
| Implícito: ferramenta Python | **Desatualizado:** hoje é Nim; PyPI parado em 29.3.1, atual 31.10.0. | `gh api .../languages`, PyPI, Homebrew |

## Ver também

- [[ffmpeg]] · [[opentimelineio]] · [[master-skills]] · [[pyscenedetect]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor): README, LICENSE, release 31.10.0, linguagens (lidos em 2026-11-26)
- [pypi.org/project/auto-editor](https://pypi.org/project/auto-editor/): 29.3.1 (2026-11-26)
- [formulae.brew.sh/api/formula/auto-editor.json](https://formulae.brew.sh/api/formula/auto-editor.json): 31.10.0, Unlicense (2026-11-26)
- Local: `05-Editor/formatos/vlog-rotina/GUIA.md` (item 8) e `scripts/pausas.py` (2026-11-26)
