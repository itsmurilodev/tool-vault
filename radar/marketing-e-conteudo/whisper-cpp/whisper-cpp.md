---
titulo: "whisper.cpp — transcrição local do Whisper em C/C++ (com o Whisper da OpenAI como referência)"
resumo: "Transcritor do 05-Editor desde o primeiro commit: whisper-cli com large-v3-turbo q5_0, DTW palavra a palavra e VAD Silero. MIT, 55 mil estrelas, 1.9.6 de 23/11/2026 (Mac em 1.9.5). Adotar. O mesmo pacote já traz parakeet-cli."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, audio, transcricao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Transcrição local em português no Mac (Metal): ingestão e catálogo de brutos, tempos de palavra para EDL e legenda, verificação de fala no corte (whisper-cli) e detecção de fala pelo VAD Silero (whisper-vad-speech-segments). Padrão do 05-Editor."
quando_nao_usar: "Como prova de texto, número ou hora (inventa e erra: '11h84'); como única fonte de borda de palavra (o DTW cola palavras; o Editor corrige com VAD em fala.py e, em caso contestado, com WhisperX); diarização (pyannote); transcrição que precise de SLA ou escala sem infraestrutura."
pre_requisito: "Homebrew `whisper.cpp` e modelos em ~/.local/share/whisper-cpp/ (ggml-large-v3-turbo-q5_0.bin e ggml-silero-v5.1.2.bin)."
---

# whisper.cpp

> **Radar: ✅ adotar.** Já é o transcritor do 05-Editor. O que a pesquisa recomenda (adotar e validar em português) já foi feito, e com um modelo maior do que ela sugere para o M4.

## O que é

`ggml-org/whisper.cpp`, de Georgi Gerganov e colaboradores (organização ggml, a mesma do llama.cpp). Porta o modelo Whisper da OpenAI para C/C++: CLI (`whisper-cli`), API C, servidor HTTP (`whisper-server`), modelos quantizados (GGML), Metal e Core ML no Apple Silicon, CUDA/Vulkan em outras placas, VAD Silero embutido. Dados via `gh api` em 2026-11-26:

- Licença **MIT**, 55,6 mil estrelas, 6,4 mil forks, ~1.195 contribuidores (com anônimos), criado em 2022-09-25, push no mesmo dia da leitura.
- Última release **v1.9.6 em 2026-11-23** (correções de CI, saída `wts` da CLI, sincronização do ggml 1.0.0). Homebrew: fórmula `whisper.cpp` em 1.9.6. **No Mac: 1.9.5.**
- O pacote instalado traz também `parakeet-cli` e `parakeet-quantize`: o whisper.cpp roda o modelo NVIDIA Parakeet TDT 0.6B v3 em GGUF (ver [[parakeet]]).

### Whisper da OpenAI (referência)

`openai/whisper`: o modelo e a implementação de referência em PyTorch. MIT (código e pesos), 113,6 mil estrelas, 84 contribuidores, última release **v20250625** (junho de 2025), último push em 2026-08-31: o repositório está praticamente parado; quem evolui o uso local são as reimplementações (whisper.cpp, faster-whisper). Tabela de VRAM do README: tiny/base ~1 GB, small ~2 GB, medium ~5 GB, turbo ~6 GB, large ~10 GB. **Não usar direto** no Editor: o whisper.cpp roda os mesmos pesos com menos memória e com Metal.

### Uso real no 05-Editor

- `scripts/ingerir.sh`: `whisper-cli -m ggml-large-v3-turbo-q5_0.bin -l pt -otxt` por clipe, para o inventário.
- `verificar_fala.py`, `validar_corte.py`: palavra a palavra (`-ml 1 -sow -oj`), com `-dtw large.v3.turbo` para tempo de palavra.
- `analisar_referencia.py`: `--vad -vm ggml-silero-v5.1.2.bin` em vídeo de referência.
- `pausas.py`, `verificar_qualidade.py`: `whisper-vad-speech-segments` (VAD Silero) para achar fala e pausa, no lugar de limiar de energia.
- `fala.py`: corrige o DTW, que "cola o início de uma palavra no fim da anterior", usando as pausas do VAD.
- Falhas conhecidas e documentadas na ficha [[whisperx]]: "11h84" no lugar de "11h34", "O" fantasma no 2B1E. Por isso a hora vem dos metadados (`ffprobe`), não da fala.

## Quando usar

- Tudo o que o Editor já faz (acima). Para transcrição nova em outro projeto (reunião, aula), o mesmo binário e modelo servem; reunião com cliente só com consentimento.
- Ditado pessoal não é aqui: é o [[openwhispr]] (adotado), que usa whisper.cpp por baixo.

## Quando não usar

- Para confirmar número, nome próprio ou hora. Usar metadados e revisão.
- Para borda exata de palavra em corte contestado: VAD + revisão; WhisperX como segunda medição.
- Diarização: [[pyannote-audio]].

## Como usar

1. Comandos e modelos no `05-Editor/guias/edicao-ia.md`; não trocar o modelo sem medir.
2. **Atualização 1.9.5 → 1.9.6:** baixa prioridade (as mudanças listadas são de build, ggml e a saída `wts`). Testar no lote de referência antes.
3. **VAD:** o README atual usa o Silero **v6.2.0** como exemplo (`ggml-org/whisper-vad` tem v5.1.2 e v6.2.0); o Editor usa v5.1.2. Trocar é teste A/B em `pausas.py` com cortes já aprovados, não atualização automática.
4. **Core ML / ANE:** o README diz que o encoder via Core ML fica mais de 3× mais rápido que só CPU e cita o ANEForge (~2× sobre o Core ML, benchmark do autor). Só vale se o tempo de transcrição virar gargalo medido; hoje o Editor usa Metal.

## Riscos e custos

- Grátis, local, sem envio de áudio. Custo: ~574 MB do modelo turbo q5_0 + 0,9 MB do VAD em disco, CPU/GPU do Mac.
- Alucinação em silêncio (o guia do Editor registra: sem VAD "o Whisper inventa texto em clipe sem fala").
- Mudança rápida do projeto (release frequente, ggml acaba de ir a 1.0.0): fixar a versão no guia ao validar um lote.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| Versões 1.9.5 (guia) e 1.9.6 (pesquisa) | **Confere.** 1.9.6 em 2026-11-23. O Mac está em 1.9.5. | releases do GitHub; Cellar local |
| MIT; Metal, Core ML, CUDA; VAD; servidor HTTP | Confere. | README do whisper.cpp |
| Tabela de tamanhos (tiny 75 MiB/273 MB … large 2,9 GiB/3,9 GB) | Confere com o README. | README |
| "MacBook Air M4/16 GB: Small ou Medium" | **Contradiz o uso real:** o Editor roda large-v3-turbo q5_0 no M4 de 16 GB desde 11/2026. | `guias/edicao-ia.md`, scripts |
| Whisper da OpenAI: código e pesos MIT; VRAM tiny/base 1 GB … large 10 GB, turbo 6 GB | Confere. | README e LICENSE de `openai/whisper` |
| "Pode inventar palavras, errar nomes e números, timestamps imprecisos" | Confere, com casos medidos no Editor ("11h84", "O" fantasma, DTW colando palavras). | [[whisperx]], `fala.py` |
| "PC RTX 5060 para comparar com Faster-Whisper" | [INCERTO]: o vault não registra esse PC. | — |
| Prioridade "Alta" / "Adotar" | Confere, e o item já está adotado na prática. | 05-Editor |

## Ver também

- [[transcricao-local-comparativo]] · [[parakeet]] · [[faster-whisper]] · [[whisperx]] · [[openwhispr]] · [[ffmpeg]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp): README, release v1.9.6, `examples/parakeet-cli` (lidos em 2026-11-26)
- [github.com/openai/whisper](https://github.com/openai/whisper): README (tabela de modelos), LICENSE, release v20250625 (2026-11-26)
- [huggingface.co/ggml-org/whisper-vad](https://huggingface.co/ggml-org/whisper-vad): arquivos v5.1.2 e v6.2.0 (2026-11-26)
- [formulae.brew.sh/api/formula/whisper.cpp.json](https://formulae.brew.sh/api/formula/whisper.cpp.json): 1.9.6, MIT (2026-11-26)
- Local: `/opt/homebrew/Cellar/whisper.cpp/1.9.5`, `~/.local/share/whisper-cpp/`, `05-Editor/scripts/` e `guias/edicao-ia.md` (2026-11-26)
