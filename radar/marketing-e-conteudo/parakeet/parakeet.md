---
titulo: "NVIDIA Parakeet TDT 0.6B v3 — reconhecimento de fala multilíngue com tempo por token"
resumo: "Modelo ASR da NVIDIA, CC BY 4.0 (uso comercial com atribuição), 25 línguas europeias, português treinado em PT-PT. Já roda no Mac pelo parakeet-cli do whisper.cpp instalado. Testar no 05-Editor como segunda transcrição em clipes onde o Whisper erra, sem trocar o transcritor."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, audio, transcricao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: testar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "TESTE no 05-Editor: segunda transcrição local nos clipes em que o whisper-cli errou ou inventou (casos do vid09: 'O' fantasma no 2B1E, '11h84' no 3633) e em 10–20 clipes anotados em PT-BR. Medir WER, borda de palavra contra o VAD e tempo, com o parakeet-cli do whisper.cpp já instalado."
quando_nao_usar: "Como substituto do whisper.cpp sem o A/B (o português do treino é europeu e os benchmarks são de PT-BR misturado); como prova de texto ou hora; para tradução; via NeMo/PyTorch no Mac (dependências pesadas, o caminho é o GGUF); sem registrar a atribuição CC BY 4.0 se o texto for publicado."
pre_requisito: "whisper.cpp com parakeet-cli (já em /opt/homebrew/Cellar/whisper.cpp/1.9.5/bin), um modelo GGUF baixado de ggml-org/parakeet-GGUF (q8_0 ~669 MB) e clipes com texto e bordas anotados."
---

# NVIDIA Parakeet TDT 0.6B v3

> **Radar: 🧪 testar.** Custo de teste quase zero (o binário já está instalado) e há dor medida no Whisper. Mas o português dele é europeu: só entra no fluxo se ganhar do whisper.cpp nos clipes do Murilo.

## O que é

Família de modelos de reconhecimento de fala (ASR) da NVIDIA, treinada com o framework NeMo. O **parakeet-tdt-0.6b-v3** (600 M parâmetros, FastConformer + decodificador TDT) estende o v2 (só inglês) para **25 línguas europeias**, com detecção automática de língua, pontuação, maiúsculas e tempos por palavra e por segmento (model card no Hugging Face, lido em 2026-11-26):

- **Licença do modelo: CC BY 4.0** ("ready for commercial/non-commercial use"). Exige atribuição; não é MIT como o Whisper. Não é gated (baixa sem aceite). 558,9 mil downloads/mês, 1.303 curtidas, criado em 2025-08-04, card atualizado em 2026-08-05.
- **Português:** está na lista (`pt`), mas o card avisa que "our training data uses European Portuguese while most benchmarks use Brazilian Portuguese". WER de teste em português informado no card: FLEURS 4,76 %, Multilingual LibriSpeech 7,5 %, CoVoST2 3,96 % (sem pontuação/maiúsculas). São números da NVIDIA, em fala lida e limpa; não dizem nada sobre o óculos com vento e ruído do Editor.
- **Áudio longo:** até 24 min com atenção completa (numa A100 80 GB) ou até 3 h com atenção local. Os clipes do Editor são curtos; irrelevante.
- **Framework:** NeMo, hoje em `NVIDIA-NeMo/Speech` (o `NVIDIA/NeMo` redireciona para lá): Apache-2.0, 18,8 mil estrelas, ~535 contribuidores, v3.0.0 em 2026-08-07.

### Caminho no Mac: whisper.cpp

O `ggml-org/whisper.cpp` tem `examples/parakeet-cli`, `include/parakeet.h` e `src/parakeet.cpp`, e o **bottle 1.9.5 instalado no Mac já traz `parakeet-cli` e `parakeet-quantize`**. Os pesos convertidos estão em `ggml-org/parakeet-GGUF` (criado em 2026-06-16): f32 2,51 GB, f16 1,26 GB, q8_0 669 MB, q4_k 416 MB, q4_0 356 MB. O repositório GGUF se declara MIT, mas é conversão de um modelo CC BY 4.0: a obrigação de atribuição da origem continua (inferência minha, não parecer jurídico).

Opções do `parakeet-cli` no master (lidas no código, 2026-11-26): `-m`, `-f`, `-t`, `-ng` (sem GPU), `-ps` (imprime segmentos e tokens com `t0`/`t1`), `-otxt`, `-of`, `-np`. **Não há saída JSON** como o `-oj` do `whisper-cli`: para o A/B de bordas é preciso ler o texto do `-ps`. A unidade de `t0`/`t1` não está documentada no README: [INCERTO].

O [[openwhispr]] (adotado para ditado) já oferece Parakeet localmente, mas por outro motor: `sherpa-onnx`, sobre ONNX Runtime (README do OpenWhispr). Não serve para o Editor, que precisa de CLI em script.

## Quando usar

- Como **segunda opinião** de texto nos clipes onde o Whisper já mostrou erro, junto com VAD e metadados. Se as duas transcrições divergem, o trecho vai para revisão humana; se concordam, aumenta a confiança.
- Se o A/B mostrar ganho claro em PT-BR (WER e bordas) com tempo aceitável, propor troca no `ingerir.sh` em ficha nova, não por conta própria.

## Quando não usar

- Trocar o transcritor do Fluxo 1 sem o teste.
- Pegar a hora ou número falado como verdade (vale a mesma regra do Whisper).
- Usar via NeMo + PyTorch no Mac: é o caminho pesado; o GGUF no whisper.cpp basta.

## Como usar

1. Baixar **um** GGUF (q8_0) para `~/.local/share/whisper-cpp/` com pedido do Murilo (é download de ~669 MB).
2. Converter os mesmos WAV 16 kHz da ingestão e rodar `parakeet-cli -m <modelo> -f <wav> -ps -np` nos recortes do vid09 e em 10–20 clipes anotados.
3. Comparar com `whisper-cli` (mesmo recorte): WER contra o texto anotado, bordas contra o VAD (`pausas.py`), tempo e memória. Registrar o resultado nesta ficha.
4. Critério para promover: menos erro de texto em PT-BR **e** bordas não piores que o DTW corrigido por `fala.py`. Senão, evitar.

## Riscos e custos

- **Variante do português:** treino em PT-PT; pode errar vocabulário e prosódia do PT-BR. É o risco principal.
- **Atribuição CC BY 4.0** se texto gerado pelo modelo for publicado (legenda): registrar o crédito no guia do Editor. [INCERTO] se legenda gerada conta como "material adaptado"; perguntar ao Jurídico Async se for para cliente.
- **Suporte novo no whisper.cpp** (2026): API e opções podem mudar entre versões; fixar a versão no teste.
- Disco: 0,36–2,5 GB conforme a quantização.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| "Parakeet TDT 0.6B v3, 600 M parâmetros, português, timestamps e pontuação" | Confere. | model card |
| "Licença CC BY 4.0" | Confere. | model card (`license: cc-by-4.0`) |
| "Português: Sim" | **Incompleto:** é português **europeu** no treino, e a própria NVIDIA atribui parte da diferença nos benchmarks a isso. | model card, nota 2 |
| "Integração via runtimes do NeMo e HyperFrames" | NeMo confere. **Caminho mais simples omitido:** o whisper.cpp já roda Parakeet (`parakeet-cli`), e está instalado no Mac. HyperFrames: não conferi. [INCERTO] | whisper.cpp `examples/parakeet-cli`; Cellar local |
| "Timestamps disponíveis no modelo/runtime" | Confere no modelo; no `parakeet-cli` só por `-ps` (texto), sem JSON. | código do `parakeet-cli` |
| "Prioridade alta para teste" | Concordo com o teste, pelo custo baixo e pela dor medida no Whisper, não pela prioridade do relatório. | [[whisperx]] |

## Ver também

- [[transcricao-local-comparativo]] · [[whisper-cpp]] · [[whisperx]] · [[openwhispr]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [huggingface.co/nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3): model card, licença, línguas, WER, nota sobre PT-PT (lido em 2026-11-26)
- [huggingface.co/ggml-org/parakeet-GGUF](https://huggingface.co/ggml-org/parakeet-GGUF): arquivos e tamanhos (2026-11-26)
- [whisper.cpp `examples/parakeet-cli`](https://github.com/ggml-org/whisper.cpp/tree/master/examples/parakeet-cli): README e código das opções (2026-11-26)
- [github.com/NVIDIA-NeMo/Speech](https://github.com/NVIDIA-NeMo/Speech): licença e release (2026-11-26)
- [README do OpenWhispr](https://github.com/OpenWhispr/openwhispr): Parakeet via sherpa-onnx (2026-11-26)
- Local: `/opt/homebrew/Cellar/whisper.cpp/1.9.5/bin/parakeet-cli` (listado, não executado, 2026-11-26)
