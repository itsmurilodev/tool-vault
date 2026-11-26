---
titulo: "Kokoro TTS (Kokoro-82M) — modelo de voz local leve, com pesos Apache-2.0"
resumo: "Modelo de síntese de fala com 82 milhões de parâmetros e biblioteca Python (código e pesos Apache-2.0), roda em CPU. Tem 3 vozes pt-BR sem nota de qualidade publicada, e a fonética do português passa pelo espeak-ng (GPL-3.0). Nenhum fluxo atual usa voz sintética. Avaliar; dentro de app, o VoiceStudio já roda o Kokoro."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, voz, tts, open-source]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: precisar de narração sintética em pt-BR gerada por código (tutorial ou avulso sem a sua voz, voz de um produto, áudio de acessibilidade), em volume que torne o custo por caractere de API relevante. Primeiro passo: ouvir pf_dora, pm_alex e pm_santa com um roteiro real."
quando_nao_usar: "Clonar voz (não clona); anúncio ou locução premium sem teste de audição; Python 3.13+ com o pacote oficial (exige <3.13); empacotar num produto distribuído sem revisar a GPL do espeak-ng; ao lado do VoiceStudio para o mesmo trabalho manual."
pre_requisito: "Roteiro real em pt-BR para teste de audição, Python 3.10–3.12 isolado (ou kokoro-onnx, até 3.13) e espeak-ng instalado."
---

# Kokoro TTS

> **Radar: ⏳ avaliar.** Licença limpa e leve o bastante para rodar no Mac M4 sem GPU dedicada. Mas o português é o ponto fraco declarado pelo próprio autor, e hoje nenhum vídeo seu usa voz sintética: você grava a sua.

## O que é

- **Modelo:** `hexgrad/Kokoro-82M` no Hugging Face. 82 milhões de parâmetros, base StyleTTS 2, v1.0 de 2025-01-27, com 8 idiomas e 54 vozes. **Licença Apache-2.0** (card do modelo). 7.528 likes e ~13,7 milhões de downloads no último mês (API do HF, 2026-11-26). Treinado por `@rzvzn` com "algumas centenas de horas" de áudio de domínio público, CC BY e **áudio sintético gerado por modelos fechados de grandes provedores** (card do modelo).
- **Biblioteca:** `hexgrad/kokoro` (`pip install kokoro`), Apache-2.0, 10.395 estrelas, ~22 contribuidores. Sem releases no GitHub; versão 0.9.4 no PyPI, que **exige Python >=3.10,<3.13**. Último push em 2025-08: o modelo está estável, não em evolução.
- **Alternativa ONNX:** `thewh1teagle/kokoro-onnx` (MIT, 2.929 estrelas, `kokoro-onnx` 0.6.1, Python >=3.10,<3.14), roda com onnxruntime.

**Português do Brasil** (`VOICES.md`): `lang_code='p'`, 1 voz feminina (`pf_dora`) e 2 masculinas (`pm_alex`, `pm_santa`). Ao contrário do inglês, as vozes pt-BR **não têm nota de qualidade** publicada. O autor avisa que o suporte a idiomas não ingleses "pode ser fraco" por G2P e falta de dados de treino. A conversão texto → fonemas do pt-BR usa o **espeak-ng** (`pt-br`), carregado pelo `misaki`/`phonemizer`.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Kokoro-82M, 82 milhões de parâmetros, vários idiomas, geração local, ajuste de velocidade | ✅ | card do modelo, README |
| Vozes PT-BR `pf_dora`, `pm_alex`, `pm_santa` | ✅, mas **sem nota de qualidade** | `VOICES.md` |
| "Pesos Apache-2.0; gratuito localmente" | ✅ pesos e código Apache-2.0 | card do modelo, `gh api` |
| "Verificar licenças de vozes e dependências" | ⚠️ Ponto real: o **espeak-ng é GPL-3.0** e é necessário para o pt-BR | `gh api repos/espeak-ng/espeak-ng`, `VOICES.md` |
| "Python 3.13 em ambiente isolado é ponto de partida" | ❌ O pacote `kokoro` 0.9.4 exige **<3.13**; o `kokoro-onnx` 0.6.1 aceita até 3.13 | PyPI |
| "CPU e ONNX" | ✅ via `kokoro-onnx` (projeto de terceiro) | `gh api` |
| "Wrapper PT-BR" (fonte citada pelo relatório) | [INCERTO]: o relatório não dá o link; não identifiquei qual é | — |
| Custo de referência | O card cita mercado de API abaixo de US$ 1 por milhão de caracteres (abril de 2025) | card do modelo |

## Encaixe com o que já está no radar

- **[[voicestudio]]** (⏳ avaliar) é um **app** com vários motores de voz e já roda o Kokoro pelo motor MLX-Audio no Apple Silicon (`docs/engines/README.md`). Não são concorrentes: para narrar à mão, use o VoiceStudio; para gerar voz **por código** (pipeline, API interna), use a biblioteca Kokoro. Não monte os dois para o mesmo trabalho.
- **[[elevenlabs]]** é a opção paga quando a qualidade do pt-BR do Kokoro não bastar.
- **[[podcastfy]]** não suporta Kokoro: seria preciso escrever o adaptador.

## Quando usar

- Narração de tutorial ou avulso em que a sua voz não é o ponto, depois de um teste de audição com roteiro real nas três vozes.
- Voz num produto (aviso falado, acessibilidade), com o modelo carregado num serviço interno e cache por texto + voz + velocidade + versão.

## Quando não usar

- Vlog e POV: a sua voz é o conteúdo.
- Locução de anúncio sem teste: pronúncia de nomes, siglas e termos técnicos em português é onde o G2P do espeak-ng erra.
- Clonagem: o Kokoro não clona voz.

## Como usar

1. Não instalar agora. No gatilho, ambiente isolado com Python 3.12 e `espeak-ng`.
2. Gerar o mesmo roteiro com `pf_dora`, `pm_alex` e `pm_santa` e comparar com o ElevenLabs (Multilingual v2 ou Flash v2.5) às cegas.
3. Registrar aqui o resultado e a versão do modelo.

## Riscos e custos

- **Licença em camadas:** código e pesos Apache-2.0; o **espeak-ng é GPL-3.0**. Uso interno, gerando áudio, não cria obrigação. Distribuir um produto que embute o espeak-ng pede revisão jurídica. Não é parecer jurídico.
- **Origem dos dados:** parte do treino é áudio sintético de modelos fechados de terceiros. Os termos desses provedores podem restringir esse uso; o risco é do autor do modelo, mas vale saber. [INCERTO] quanto ao efeito prático.
- **Qualidade pt-BR:** sem nota publicada e com aviso do próprio autor.
- **Manutenção:** biblioteca sem push desde 2025-08.

## Ver também

- [[voicestudio]] · [[elevenlabs]] · [[podcastfy]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [huggingface.co/hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M): card do modelo e `VOICES.md` (lidos em 2026-11-26)
- [github.com/hexgrad/kokoro](https://github.com/hexgrad/kokoro): README e metadados (via `gh api` em 2026-11-26)
- [pypi.org/project/kokoro](https://pypi.org/project/kokoro/) e [pypi.org/project/kokoro-onnx](https://pypi.org/project/kokoro-onnx/): versões e `requires_python` (2026-11-26)
- [github.com/espeak-ng/espeak-ng](https://github.com/espeak-ng/espeak-ng): licença GPL-3.0 (2026-11-26)
- [debpalash/VoiceStudio `docs/engines/README.md`](https://github.com/debpalash/VoiceStudio/blob/main/docs/engines/README.md): Kokoro via MLX-Audio (2026-11-26)
