---
titulo: "Podcastfy — biblioteca Python que transforma texto em podcast conversado (alternativa ao Audio Overview do NotebookLM)"
resumo: "Apache-2.0, ~6,9 mil estrelas: gera roteiro de diálogo com um LLM e narra com TTS (OpenAI, Google/Gemini, ElevenLabs ou Edge). Sem Kokoro nativo e quase sem manutenção desde dez/2025. Nenhum projeto da Async produz áudio hoje. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, voz, audio, conteudo]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: um produto ou cliente pedir versão em áudio conversado de conteúdo recorrente (boletim, artigo, treinamento) gerada por código, em volume que o NotebookLM manual não aguenta."
quando_nao_usar: "Uso ocasional (o NotebookLM resolve sem código); conteúdo factual publicado sem revisão humana do roteiro; contar com Kokoro ou voz local sem escrever o adaptador; TTS Edge em material comercial."
pre_requisito: "Demanda recorrente de áudio, chave de LLM e de um TTS com licença comercial (OpenAI, Google ou ElevenLabs Starter+), FFmpeg e revisão humana do roteiro."
---

# Podcastfy

> **Radar: ⏳ avaliar.** A ideia é boa e a licença é limpa, mas falta a dor: nada no 05-Editor, no AsyncHub ou no site produz áudio. E o projeto está quase parado.

## O que é

`souzatharsis/podcastfy`, de Tharsis Souza. Biblioteca Python e CLI (`python -m podcastfy.client --url ...`) que lê texto, PDF, sites, vídeos do YouTube ou imagens, escreve um roteiro de conversa entre dois apresentadores com um LLM (de API ou local) e narra com um provedor de TTS. Tem exemplo em pt-BR no README.

Dados via `gh api` e PyPI em 2026-11-26: **Apache-2.0**, 6.860 estrelas, 800 forks, ~18 contribuidores, criado em 2024-09. Última release no GitHub v0.4.0 (2024-11); no PyPI, 0.4.3 (2025-12-09). Depois disso, só commits no README (divulgação de livro, mai/2026).

**Provedores de TTS no código** (`podcastfy/tts/providers`): `openai`, `elevenlabs`, `gemini`, `geminimulti` e `edge`. **Não há Kokoro:** busca no repositório sem resultado.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Biblioteca Python que transforma textos, documentos e páginas em conversas narradas; multilíngue | ✅ | README |
| SDK/biblioteca, CLI, configuração de LLM e TTS | ✅ | README, `usage/cli.md` |
| Apache-2.0; biblioteca gratuita | ✅ (o guia de licença pede atribuição "Powered by Podcastfy.ai" como cortesia, não obrigação) | `LICENSE`, `usage/license-guide.md` |
| "Integrar Kokoro para reduzir custo de voz, mediante adaptador" | ⚠️ Não existe hoje: o adaptador teria de ser escrito | `podcastfy/tts/providers` |
| "Projeto especializado; validar estabilidade" | ⚠️ Mais grave: sem código novo desde 2025-12 | `gh api`, PyPI |

## Quando usar

- Só no gatilho: áudio conversado recorrente gerado por código, para um produto ou cliente.

## Quando não usar

- Ocasionalmente: o Audio Overview do NotebookLM faz o mesmo sem código.
- Com o TTS `edge`: usa o serviço de voz do Microsoft Edge por uma via não oficial. [PROVÁVEL]: não há licença comercial clara para esse uso.
- Publicando sem revisão: o LLM inventa e o diálogo soa confiante.

## Alternativas

- NotebookLM (manual, sem código).
- Pipeline próprio: LLM escreve o roteiro → [[kokoro-tts]] ou [[elevenlabs]] narra → FFmpeg junta. É o caminho se a dor aparecer, porque o Podcastfy está parado.

## Riscos e custos

- **Manutenção:** um mantenedor, sem commit de código há quase um ano.
- **Custo:** grátis como biblioteca; LLM e TTS de API cobram por uso.
- **Voz:** a licença comercial depende do provedor de TTS escolhido, não do Podcastfy.

## Ver também

- [[kokoro-tts]] · [[elevenlabs]] · [[voicestudio]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy): README, `usage/license-guide.md`, `podcastfy/tts/providers`, commits (via `gh api` em 2026-11-26)
- [pypi.org/project/podcastfy](https://pypi.org/project/podcastfy/): versões e datas (2026-11-26)
