---
titulo: "Transcrição local — whisper.cpp, Faster-Whisper, WhisperX, Parakeet, Buzz e OpenWhispr: qual usar"
resumo: "No 05-Editor a transcrição é do whisper.cpp (adotado) com VAD Silero; WhisperX é a segunda medição de borda em caso contestado; Parakeet entra como teste de segunda transcrição. Faster-Whisper só com GPU NVIDIA. Apps: OpenWhispr para ditado; Buzz só para legenda de arquivo avulso fora do 05-Editor (avaliar)."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, transcricao, comparacao, audio]
status: ativo
atualizado: 2026-11-26
---

# Transcrição local: qual usar

## 📌 Resumo

Para o **05-Editor**, a resposta já existe e funciona: **whisper.cpp** (`whisper-cli`, large-v3-turbo q5_0, DTW palavra a palavra) com o **VAD Silero** do próprio whisper.cpp e a correção de bordas do `fala.py`. Tudo o que vem depois é **segunda opinião** para os casos em que o Whisper erra, não troca de transcritor.

> 💡 **Analogia:** um tradutor da casa e dois revisores chamados só quando o texto é contestado. Ninguém contrata um segundo tradutor para traduzir tudo de novo.

## 🧭 Como decidir

```mermaid
flowchart TD
    A["Preciso de texto a partir de áudio"] --> B{"Para quê?"}
    B -- "Ditado meu, prompt, nota" --> O["OpenWhispr (adotado)"]
    B -- "Vídeo do 05-Editor" --> C["whisper.cpp + VAD Silero (adotado)"]
    C --> D{"Texto ou borda contestados?"}
    D -- "borda de palavra" --> X["WhisperX como 2ª medição (testar)"]
    D -- "texto/número" --> P["Parakeet via parakeet-cli como 2ª transcrição (testar)<br/>+ metadados e revisão humana"]
    B -- "Lote em GPU NVIDIA ou worker Python em servidor" --> F["Faster-Whisper (avaliar)"]
    B -- "Várias vozes" --> Y["pyannote.audio (avaliar)"]
```

## 📋 Comparação

| Item | O que é | Licença | No Mac (M4) | Força | Limite | Radar |
| --- | --- | --- | --- | --- | --- | --- |
| [[whisper-cpp]] | Whisper em C/C++ (CLI, servidor) | MIT (código e pesos) | Metal, Core ML; instalado (1.9.5) | Integrado a todos os scripts do Editor; VAD embutido; traz `parakeet-cli` | Inventa texto/número; DTW cola palavras | ✅ adotar |
| [[faster-whisper]] | Whisper em CTranslate2 (Python) | MIT | CPU; Metal experimental no CTranslate2 | Batch e velocidade em CUDA | Mesmos pesos, mesmos erros; dependências CUDA | ⏳ avaliar |
| [[whisperx]] | faster-whisper + alinhamento wav2vec2 (+ pyannote) | BSD-2 (código); modelo PT Apache-2.0 | CPU; testado no Editor (alinhamento) | Borda de palavra por alinhamento forçado | Alinha até palavra inventada; ~1,57 GB de download | 🧪 testar |
| [[parakeet]] | Modelo NVIDIA TDT 0.6B v3 | CC BY 4.0 (atribuição) | `parakeet-cli` já instalado; GGUF 0,36–2,5 GB | Outro modelo, outra família de erro; tempo por token | Português europeu no treino; sem saída JSON na CLI | 🧪 testar |
| [[pyannote-audio]] | Diarização (quem fala quando) | MIT; modelo CC BY 4.0 com aceite | CPU | Turnos de várias vozes | Não corrige texto nem borda | ⏳ avaliar |
| [[openwhispr]] | App de ditado (whisper.cpp e Parakeet via sherpa-onnx/ONNX Runtime) | MIT | App desktop | Tecla de atalho, local | Não é pipeline de vídeo | ✅ adotar (produtividade) |
| Buzz (`chidiwilliams/buzz`) | App desktop de transcrição de arquivos | MIT · 23,1 mil ★ · v1.4.5 (ago/2026) | App (.dmg pelo SourceForge) | Interface, SRT/VTT, pasta vigiada, CLI | Duplica OpenWhispr (app) e whisper.cpp (scripts) no 05-Editor; fora dele, só com o gatilho da ficha [[buzz]] | ⏳ avaliar |
| Whisper da OpenAI (`openai/whisper`) | Implementação de referência em PyTorch | MIT | CPU/GPU via PyTorch | Referência dos pesos | Parado (release de jun/2025); mais memória | ⛔ evitar uso direto (detalhes em [[whisper-cpp]]) |
| API gerenciada (ex.: ElevenLabs Scribe) | Transcrição na nuvem | Comercial | — | SLA, escala, diarização | Custo por hora e áudio sai da máquina; preço não conferido aqui [INCERTO] | ⏳ avaliar só com SLA/escala de cliente |

ONNX Runtime não ganha ficha: é o motor por baixo do Parakeet no OpenWhispr (sherpa-onnx) e do [[uniface]]. Entra quando o modelo escolhido já vier em ONNX, não como decisão própria.

## ✅ Regra para o 05-Editor

1. **Transcrição:** whisper.cpp, como está. Não instalar Faster-Whisper nem Buzz.
2. **Hora e números:** metadados (`ffprobe`), nunca a fala.
3. **Pausa:** VAD Silero (`pausas.py`), não limiar de volume.
4. **Caso contestado:** recorte com contexto → WhisperX (borda) e/ou Parakeet (texto) → revisão humana. Divergência entre os dois vira revisão, nunca correção automática.
5. Promover qualquer segundo modelo só com A/B registrado na ficha dele.

## 🔗 Relacionados

- [[ffmpeg]] · [[whisper-cpp]] · [[parakeet]] · [[whisperx]] · [[faster-whisper]] · [[pyannote-audio]] · [[openwhispr]]
- Voltar a [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- Fichas citadas (todas com fontes primárias lidas em 2026-11-19 a 2026-11-26)
- [github.com/chidiwilliams/buzz](https://github.com/chidiwilliams/buzz): README, licença MIT, release v1.4.5 via `gh api` (2026-11-26)
- [README do OpenWhispr](https://github.com/OpenWhispr/openwhispr): whisper.cpp e sherpa-onnx (2026-11-26)
- `05-Editor/guias/edicao-ia.md` e `scripts/` (2026-11-26)
