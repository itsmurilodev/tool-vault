---
titulo: "Faster-Whisper — Whisper reimplementado em CTranslate2 (Python, forte em GPU NVIDIA)"
resumo: "Biblioteca Python MIT da SYSTRAN, até 4× mais rápida que o Whisper da OpenAI segundo o README, com batch e VAD. Brilha em CUDA; no Mac roda em CPU (Metal do CTranslate2 é experimental). Concorre com o whisper.cpp, já adotado. Avaliar só se surgir worker NVIDIA ou pipeline Python em servidor."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, audio, transcricao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: existir uma máquina com GPU NVIDIA (CUDA 12 + cuDNN 9) dedicada a transcrição em lote, ou um serviço Python em servidor (ex.: worker de um SaaS de edição) em que a API Python com batch e word_timestamps seja mais simples que chamar o whisper-cli. Comparar com whisper.cpp no mesmo áudio antes de trocar."
quando_nao_usar: "No 05-Editor no Mac hoje: o whisper.cpp com Metal já transcreve e está integrado aos scripts; somar faster-whisper seria um segundo transcritor. Também não instalar só para usar o WhisperX completo: o teste do WhisperX reaproveitou o Whisper do Editor."
pre_requisito: "Python 3.9+ em venv isolado; para GPU, NVIDIA com CUDA 12 e cuDNN 9 (ou ctranslate2 antigo para CUDA 11). Um conjunto de áudios anotados em PT-BR para comparar."
---

# Faster-Whisper

> **Radar: ⏳ avaliar.** Bom projeto, mas resolve a mesma dor que o whisper.cpp já resolve no Mac. O ganho dele aparece em GPU NVIDIA, e o vault não registra essa máquina.

## O que é

`SYSTRAN/faster-whisper`: reimplementação do Whisper sobre o **CTranslate2** (motor de inferência de Transformers da OpenNMT). Biblioteca Python (`WhisperModel`, `BatchedInferencePipeline`), quantização int8/float16, `word_timestamps=True`, VAD Silero integrado (`vad_filter=True`; por padrão só remove silêncio acima de 2 s). É o transcritor que o WhisperX usa por baixo. Dados via `gh api` em 2026-11-26:

- Licença **MIT**, 27,0 mil estrelas, 2,3 mil forks, ~55 contribuidores, criado em 2023-02-11.
- Última release **v1.2.1 em 2025-10-31** (PyPI igual), mas commits seguem: 5 entre 2026-11-02 e 2026-11-12 (batch sem VAD, dtype, desempenho de `collect_chunks`). Release parada há um ano com código ativo: instalar do PyPI pega o código de 2025.
- CTranslate2 (MIT, 4,8 mil estrelas) v4.9.1 em 2026-11-22. Suporta CPU x86-64 e ARM64 (Apple Accelerate) e GPU NVIDIA/ROCm; **Apple Metal é experimental** (`device="mps"`, nunca escolhido por `device="auto"`). Se o faster-whisper repassa `mps` hoje: [INCERTO], não testei.

**Benchmarks do README (do autor, não reproduzidos):** "até 4 vezes mais rápido que openai/whisper com a mesma precisão". Em GPU RTX 3070 Ti 8 GB (CUDA 12.4), large-v2 int8 em 59 s e 16 s com `batch_size=8`; em CPU, small int8 em 1m42s, 51 s com batch. Nenhum é comparação com whisper.cpp em Apple Silicon.

## Quando usar

- Worker de transcrição em GPU NVIDIA (o caso que a pesquisa imagina com um "PC RTX 5060").
- Serviço Python em Linux que precisa de batch, tempos por palavra e controle fino do VAD pela API, sem chamar binário externo.

## Quando não usar

- No 05-Editor no Mac: concorre com o [[whisper-cpp]] adotado e não tem Metal estável.
- Para "corrigir" erro de texto ou borda: são os mesmos pesos do Whisper; os erros ("11h84", palavra fantasma) não somem por trocar o motor.

## Como usar

1. Só com o gatilho. Venv isolado, versão fixa, modelo baixado uma vez e carregado do disco.
2. Comparar com whisper.cpp nos mesmos clipes anotados: WER, borda de palavra contra VAD, tempo e pico de memória.

## Riscos e custos

- Grátis e local. Dependências CUDA são a parte frágil (o README documenta incompatibilidades de versão de cuDNN/CUDA).
- Modelos baixados do Hugging Face na primeira execução: fixar o modelo e operar offline depois.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| "Usa CTranslate2 e é candidato a execução CUDA" | Confere. | README |
| "Faster-Whisper favorece NVIDIA" | Confere; no Mac é CPU (Metal experimental no CTranslate2). | README do CTranslate2 |
| Prioridade "Alta", ação "Testar no PC" | **Não se aplica hoje:** o vault não registra PC NVIDIA, e no Mac concorre com o whisper.cpp adotado. Rebaixado para avaliar. | vault; 05-Editor |
| Licença "Aberto"/gratuito | Confere: MIT. | `gh api` |
| "Não pressupor velocidade sem testar" | Confere; os números do README são do autor e não comparam com whisper.cpp. | README |

## Ver também

- [[transcricao-local-comparativo]] · [[whisper-cpp]] · [[whisperx]] · [[parakeet]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper): README, release v1.2.1, commits (lidos em 2026-11-26)
- [pypi.org/project/faster-whisper](https://pypi.org/project/faster-whisper/): 1.2.1, MIT (2026-11-26)
- [github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2): README (backends, Metal experimental), release v4.9.1 (2026-11-26)
