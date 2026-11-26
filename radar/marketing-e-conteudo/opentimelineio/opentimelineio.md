---
titulo: "OpenTimelineIO — formato aberto e API para timeline de edição"
resumo: "Padrão da Academy Software Foundation (Apache-2.0) para trocar timeline entre editores (FCP XML, EDL CMX 3600, AAF via plugins). Maduro e estável. O 05-Editor não troca timeline com editor de mercado: a EDL própria vai direto ao Remotion. Avaliar com gatilho."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: precisar abrir a EDL do Fluxo 1 num editor de mercado (DaVinci Resolve, Premiere, Final Cut) para ajuste manual, receber timeline de cliente ou editor humano, ou um SaaS de edição da Async precisar importar/exportar projetos. Aí, gerar .otio a partir do edl.json em vez de escrever XML de cada editor."
quando_nao_usar: "Para o fluxo atual (edl.json → Remotion → finalizar.sh): não há troca de timeline, e trocar o contrato da EDL por OTIO seria abstração sem dor. Nem como 'schema da timeline' do orquestrador só porque é padrão."
pre_requisito: "Um editor de destino definido e um caso real de ida e volta; Python 3.9+ com `opentimelineio` e o adaptador do formato (pacote OpenTimelineIO-Plugins ou otio-*-adapter)."
---

# OpenTimelineIO

> **Radar: ⏳ avaliar.** É o padrão certo quando houver troca de timeline entre ferramentas. Hoje o 05-Editor não troca: gera a EDL e renderiza.

## O que é

`AcademySoftwareFoundation/OpenTimelineIO` (opentimeline.io): formato de intercâmbio (`.otio`, `.otioz`, `.otiod`) e API (núcleo em C++, bindings Python) para descrever timeline editorial: faixas, clipes, transições, marcadores, referências de mídia. O README diz que é "maduro", com API "considerada estável", e "suportado nativamente na maioria dos editores não lineares". Dados via `gh api` e PyPI em 2026-11-26:

- Licença **Apache-2.0**, 2,1 mil estrelas, 366 forks, ~95 contribuidores, criado em 2016-08-23, push em 2026-11-25. Sem "releases" no GitHub; a última tag é **v0.18.1** (commit de 2025-11-08; PyPI 0.18.1 em 2025-11-09). Suporta Python 3.9 a 3.15.
- **Adaptadores separados desde a v0.16:** o pacote `OpenTimelineIO` traz só o núcleo e os formatos nativos; FCP XML, AAF, EDL CMX 3600 e outros estão em repositórios próprios e no pacote `OpenTimelineIO-Plugins`. Os pacotes `otio-cmx3600-adapter`, `otio-fcp-adapter` e `otio-fcpx-xml-adapter` no PyPI estão em 1.0.0 desde julho de 2023.

## Encaixe no 05-Editor

- O contrato atual é próprio: `montar_edl.py` gera o `edl.json`, que `preparar_trechos.py` e a composição `Lote` do Remotion consomem. O Fluxo 2 usa o FilmCraft por MCP. Nada sai para um editor de mercado.
- O "contrato de timeline" que a pesquisa propõe para o orquestrador é JSON próprio, não OTIO. Concordo com ela: OTIO só se houver interoperabilidade de fato.
- Se um dia valer, o ganho é **um conversor `edl.json → .otio`** e deixar o adaptador gerar o XML de cada editor, em vez de manter um export por editor (o que o [[auto-editor]] faz internamente).

## Quando usar

- Ida e volta com editor humano (cliente que quer ajustar no Resolve/Premiere).
- Produto de edição da Async que precise importar ou exportar projetos.

## Quando não usar

- Fluxo 1 de hoje. Somaria um formato e uma biblioteca sem tirar nenhum.

## Como usar

1. Com o gatilho: venv, `opentimelineio` + o adaptador do editor de destino, versão fixa.
2. Escrever o conversor do `edl.json` e validar abrindo o resultado no editor de destino, conferindo tempos de entrada e saída quadro a quadro.

## Riscos e custos

- Grátis, Apache-2.0, fundação neutra (ASWF): risco de abandono baixo.
- Adaptadores com manutenção menor que o núcleo (os do PyPI estão em 1.0.0 desde 2023); a fidelidade de efeitos e transições varia por editor. Cortes simples costumam passar; efeitos, não ([INCERTO]: não testei).

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| "Interoperabilidade; depende de adaptadores" | Confere, e os adaptadores saíram do pacote principal desde a v0.16. | README |
| Prioridade "Média", ação "Avaliar" | Confere com o contexto do vault. | — |
| "Gratuito" | Confere: Apache-2.0. | `gh api` |
| Versão | A pesquisa não cita; atual v0.18.1 (nov/2025). | tags, PyPI |

## Ver também

- [[auto-editor]] · [[remotion]] · [[ffmpeg]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/AcademySoftwareFoundation/OpenTimelineIO](https://github.com/AcademySoftwareFoundation/OpenTimelineIO): README, tags (lidos em 2026-11-26)
- [pypi.org/project/OpenTimelineIO](https://pypi.org/project/OpenTimelineIO/) e pacotes `otio-*-adapter` (2026-11-26)
- [opentimelineio.readthedocs.io — adapters](https://opentimelineio.readthedocs.io/en/latest/tutorials/adapters.html) (link do README; não lido por inteiro)
- Local: `05-Editor/scripts/montar_edl.py`, `preparar_trechos.py`, `AGENTS.md` (Fluxos 1 e 2) (2026-11-26)
