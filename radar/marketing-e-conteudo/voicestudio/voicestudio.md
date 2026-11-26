---
titulo: "VoiceStudio — voz por IA local (alternativa ao ElevenLabs)"
resumo: "Clonagem e design de voz, dublagem, ditado, transcrição e audiolivro em 646 idiomas, rodando local (Apple Silicon, CUDA ou CPU). O app é AGPL; cada modelo e cada áudio gerado têm licença própria. Clonar voz exige consentimento."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, open-source, voz, conteudo]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Narração ou dublagem de conteúdo da Async com a sua voz ou com voz sintética de licença comercial."
quando_nao_usar: "Clonar voz de cliente ou de terceiro sem autorização escrita; usar modelo sem licença comercial em material comercial."
pre_requisito: "Conferir a licença de cada modelo no Model Manager do app antes do uso comercial."
---

# VoiceStudio

> **Radar: ⏳ avaliar.** Tecnicamente forte e local. O cuidado é jurídico (licença de modelo e consentimento de voz), não técnico.

## O que é

`debpalash/VoiceStudio` (106 mil estrelas desde 2026-04, AGPL-3.0). Tem mais de 7 mil commits e mais de 100 contribuidores, então a atividade é real. **[PROVÁVEL]** Parte das estrelas vem de viralização. Roda local em macOS (Metal), Windows e Linux (CUDA, ROCm ou CPU). Há versões Pro e Cloud pagas.

## Quando usar

- Narrar um vídeo ou demo da Async, ou dublar para outro idioma, com a **sua** voz ou com uma voz sintética de licença comercial.

## Quando não usar

- Com voz de cliente ou terceiro sem autorização escrita: voz é dado pessoal e biométrico.
- Com modelo cuja licença não permite uso comercial: o README avisa que pesos, vozes e áudio gerado têm licenças próprias.

## Como usar

1. Instale a release desktop.
2. No Model Manager, escolha um modelo com licença comercial e registre qual foi usado.
3. Guarde o consentimento de qualquer voz clonada que não seja a sua.

## Cruzamento com a pesquisa de 2026-11-26

Os relatórios de 2026-11-26 não citam o VoiceStudio. Eles tratam de [[kokoro-tts]] e [[elevenlabs]] e sugerem a troca "ElevenLabs → Kokoro". O que isso muda aqui:

- **Kokoro roda dentro do VoiceStudio.** O motor MLX-Audio (Apple Silicon) do VoiceStudio inclui o Kokoro (`docs/engines/README.md`, lido em 2026-11-26). Para narrar à mão, o VoiceStudio basta; a biblioteca Kokoro só faz sentido para gerar voz **por código**. Não monte os dois para o mesmo trabalho.
- **Licença em camadas, de novo.** Os pesos do Kokoro são Apache-2.0, mas a fonética do pt-BR passa pelo espeak-ng (GPL-3.0). É o mesmo cuidado de "cada modelo tem licença própria" desta ficha.
- **Dados atuais** (`gh api`, 2026-11-26): 118.796 estrelas (eram 106 mil), AGPL-3.0, push no mesmo dia.
- **Anel mantido em avaliar:** nenhum fluxo atual usa voz sintética.

## Ver também

- [[open-source-self-hosted-triagem]] · [[kokoro-tts]] · [[elevenlabs]] · [[categoria-marketing-e-conteudo]]

## Fontes

- [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) (seção *License & responsible use*)
- [debpalash/VoiceStudio `docs/engines/README.md`](https://github.com/debpalash/VoiceStudio/blob/main/docs/engines/README.md): motores, inclusive Kokoro via MLX-Audio (lido em 2026-11-26)
