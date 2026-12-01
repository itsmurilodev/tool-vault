---
titulo: "Categoria — Marketing & Conteúdo"
resumo: "Página-guia das ferramentas de SEO e produção de conteúdo: OpenSEO (dado de SEO pago por uso) e VoiceStudio (voz local) entram com projeto definido; Open Higgsfield é descartado por licença e risco. Métricas de redes sociais: Metricool em teste (MCP grátis para as três redes), Windsor.ai como alternativa paga. Vídeo: FFmpeg, whisper.cpp e yt-dlp registrados como já em uso no 05-Editor; Remotion segue o único motor."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, categoria, marketing]
status: ativo
atualizado: 2026-11-26
---

# Marketing & Conteúdo

> **Em uma frase:** ferramentas para aparecer (SEO) e produzir conteúdo (voz, imagem, vídeo). Entram **com projeto e escopo**, e o cuidado maior é com licença e dado de terceiros.

## 🧠 A ideia em linguagem simples

Nesta categoria, o custo e o risco ficam escondidos atrás do "open source":

- **OpenSEO** é gratuito, mas o dado vem de uma API paga por requisição (DataForSEO).
- **VoiceStudio** roda no seu computador, mas cada **modelo de voz** tem licença própria, e clonar a voz de alguém exige autorização.
- **Open Higgsfield** nem é open source de verdade: não tem licença, e a versão hospedada pede a sua chave de API.

> 💡 **Analogia:** um estúdio de gravação emprestado. O espaço é grátis, mas a fita, o técnico e a autorização do cantor não.

## 🧭 Como decidir

```mermaid
flowchart TD
    Q0{"O repositório tem licença<br/>e contribuidores reais?"} -- "não" --> X["Evitar"]
    Q0 -- "sim" --> Q1{"Existe projeto com escopo<br/>(cliente, campanha)?"}
    Q1 -- "não" --> W["Esperar: custo sem dor"]
    Q1 -- "sim" --> Q2{"Usa dado ou voz<br/>de terceiros?"}
    Q2 -- "sim" --> C["Só com licença comercial<br/>e consentimento registrado"]
    Q2 -- "não" --> A["Usar no projeto"]
```

## 📋 Itens da categoria

| Item | Radar | Quando usar | Ficha |
| --- | --- | --- | --- |
| OpenSEO | ⏳ avaliar | Projeto de SEO ou AEO com escopo (ex.: Hamidi) | [[openseo]] |
| VoiceStudio | ⏳ avaliar | Narração ou dublagem com a sua voz ou com modelo de licença comercial | [[voicestudio]] |
| Open Higgsfield | ⛔ evitar | Nunca. Use o serviço oficial com a sua chave guardada. | [[open-higgsfield]] |
| Metricool | ✅ adotar | Métricas D+1/D+7 de Instagram, TikTok e YouTube pelo MCP, plano Free; em uso no 05-Editor desde 2026-11-14 | [[metricool]] |
| Windsor.ai | 🧪 testar | Métricas por Reel do Instagram (pulo em 3 s, tempo médio, envios); concorre com a Metricool | [[windsor-ai]] |
| instagram-agent-skill | ⏳ avaliar | Referência de método (auditoria e pesquisa de virais), sem instalar | [[instagram-agent-skill]] |
| Repli | ⛔ evitar | Não serve para criador: é bot de DM para vendas B2B | [[repli]] |
| Remotion | ✅ adotar | Motor de render do Fluxo 1 do 05-Editor (vídeo em React) | [[remotion]] |
| UniFace | ⏳ avaliar | Biblioteca Python de rosto (detecção, rastreio, blur); pesos com licença mista; biometria sensível | [[uniface]] |
| raea | ⏳ avaliar | Motor de render na GPU (Rust + Bevy), API tipo Remotion, licença FSL; concorre com o Remotion, jovem demais | [[raea]] |
| HyperFrames | ⏳ avaliar | Avulso com motion graphics; concorre com o Remotion | [[hyperframes]] |
| claude-virality-skill | ⏳ avaliar | Checklist de gancho 0–3 s para avulso de tech (TESTE no 05-Editor) | [[claude-virality-skill]] |
| short-svg-claude | ⏳ avaliar | Short ou Reels em desenho SVG feito no Claude, com fatos conferidos; MP4 via captura de tela + ffmpeg | [[short-svg-claude]] |
| master-skills | ⏳ avaliar | Referência de revisão de EDL; não instalar | [[master-skills]] |
| WhisperX | 🧪 testar | Segunda medição em borda de fala contestada no Editor | [[whisperx]] |
| PySceneDetect | ⛔ evitar | Manter FFmpeg. Reavaliar com cortes anotados e falhas do filtro atual | [[pyscenedetect]] |
| pyannote.audio | ⏳ avaliar | Catálogo com várias vozes, após autorização de acesso ao Community-1 | [[pyannote-audio]] |
| FFmpeg + FFprobe | ✅ adotar | Processamento e inspeção de mídia do 05-Editor (ingestão, loudness, cortes, cor) | [[ffmpeg]] |
| whisper.cpp | ✅ adotar | Transcrição local do 05-Editor (whisper-cli + VAD Silero) | [[whisper-cpp]] |
| yt-dlp | ✅ adotar | Metadados de posts próprios e perfis públicos e referência pública para estudo, sem login; Termos das redes proíbem automação | [[yt-dlp]] |
| Parakeet | 🧪 testar | Segunda transcrição em clipes onde o Whisper erra (parakeet-cli do whisper.cpp) | [[parakeet]] |
| Faster-Whisper | ⏳ avaliar | Worker de transcrição em GPU NVIDIA; concorre com o whisper.cpp | [[faster-whisper]] |
| OpenTimelineIO | ⏳ avaliar | EDL que precise ir e voltar de DaVinci/Premiere/Final Cut | [[opentimelineio]] |
| Auto-Editor | ⛔ evitar | Corta por volume; o 05-Editor já corta pausa por VAD | [[auto-editor]] |
| GSAP | ⏳ avaliar | Animação dentro de composição HyperFrames ou no site, quando CSS não basta | [[gsap]] |
| Lemo-Opuscar | ⏳ avaliar | Referência de direção de arte para avulso aprovado; não embutir em produto | [[lemo-opuscar]] |
| Vox-Style Video Skill | ⏳ avaliar | Referência de explicativo estilo colagem, só se o HyperFrames entrar em teste | [[vox-style-video-skill]] |
| OneTake | ⏳ avaliar | Filme de lançamento de produto da Async, só com licença Pro | [[onetake]] |
| Claude Animation Base | ⏳ avaliar | Mascote próprio da Async/OpenBot em vídeo; nunca com o Clawd | [[claude-animation-base]] |
| gbro-collage-broll | ⛔ evitar | Parado desde julho, modelo padrão desligado | [[gbro-collage-broll]] |
| Kokoro TTS | ⏳ avaliar | Narração pt-BR gerada por código, depois de teste de audição; no app, use o VoiceStudio | [[kokoro-tts]] |
| ElevenLabs | ⏳ avaliar | Voz premium paga por cliente, quando Kokoro e VoiceStudio perderem no teste de audição | [[elevenlabs]] |
| HeyGen (avatares) | ⏳ avaliar | Vídeo com apresentador virtual ou tradução labial pago por cliente, com consentimento | [[heygen]] |
| Podcastfy | ⏳ avaliar | Áudio conversado recorrente gerado por código para produto ou cliente | [[podcastfy]] |
| MusicGen (AudioCraft) | ⛔ evitar | Nunca em material publicado: pesos CC BY-NC | [[musicgen]] |
| Upscayl | ⏳ avaliar | Imagem de cliente pequena sem original melhor; em trabalho pago, só modelo de licença comercial | [[upscayl]] |
| Postiz | ⛔ evitar | Redundante com Buffer (postar) e Metricool (medir) | [[postiz]] |

**Redes sociais, regra de concorrência:** Metricool, Windsor.ai e Buffer se sobrepõem. Use um para métricas (Metricool) e um para postar (Buffer, já integrado ao 05-Editor).

## 🔗 Relacionados

- Comparações: [[motores-de-video-por-codigo]] (Remotion × HyperFrames × raea × GSAP) · [[transcricao-local-comparativo]] (whisper.cpp × WhisperX × Parakeet × Faster-Whisper)
- [[aeo-geo-otimizacao-para-ia]] · [[open-source-self-hosted-triagem]]
- Voltar ao [[catalogo-do-radar]] · [[como-usar-o-radar]]
