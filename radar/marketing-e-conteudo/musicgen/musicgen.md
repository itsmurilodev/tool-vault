---
titulo: "MusicGen (AudioCraft, Meta) — geração de música por texto; código MIT, pesos não comerciais"
resumo: "Modelo da Meta para gerar música instrumental a partir de texto, dentro da biblioteca AudioCraft. O código é MIT, mas os pesos são CC BY-NC 4.0: não serve para vídeo publicado pela Async. Sem commit desde mar/2025 e preso a PyTorch 2.1. Evitar; usar trilha licenciada."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, audio, musica, licenca]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Nunca em material publicado ou de cliente. Só experimento pessoal, não comercial, de ambientação; reavaliar se a Meta relicenciar os pesos."
quando_nao_usar: "Trilha de vídeo do 05-Editor, de cliente ou de qualquer perfil que gere receita (CC BY-NC proíbe uso comercial); achar que o código MIT libera os pesos; Python ou PyTorch atuais sem ambiente isolado."
pre_requisito: "Nenhum para o uso real: a alternativa é trilha de biblioteca licenciada ou música própria."
---

# MusicGen (AudioCraft)

> **Radar: ⛔ evitar.** A trava é a licença: os pesos oficiais são **não comerciais**, e os vídeos da Async são comerciais. A licença MIT do código não muda isso.

## O que é

`facebookresearch/audiocraft`, da Meta. Biblioteca PyTorch de pesquisa em geração de áudio: **MusicGen** (texto e melodia → música), AudioGen (efeitos), MAGNeT, MusicGen Style, JASCO, EnCodec e Multi Band Diffusion.

Dados via `gh api`, PyPI e Hugging Face em 2026-11-26:

- 23.976 estrelas, ~38 contribuidores, criado em 2023-06. Último commit de código em **2025-03-13**; sem releases no GitHub; PyPI `audiocraft` 1.3.0 (2024-06).
- Instalação pede **Python 3.9 e PyTorch 2.1.0** (README). Antigo para o ambiente atual.
- **Licenças:** código MIT (`LICENSE`); pesos **CC BY-NC 4.0** (`LICENSE_weights`). Os cards `facebook/musicgen-small`, `-large` e `-melody` no Hugging Face também dizem `cc-by-nc-4.0`.
- Dados de treino (card do MusicGen): 20 mil horas licenciadas (Meta Music Initiative, Shutterstock, Pond5), sem vocais. O modelo não gera voz cantada realista.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Geração musical da Meta a partir de texto e melodia | ✅ | README, card do modelo |
| Pesos oficiais CC BY-NC 4.0 | ✅ | `LICENSE_weights`, cards no HF |
| Código MIT não elimina restrição dos pesos | ✅ | README, seção License |
| Python, AudioCraft, GPU desejável | ✅ (Python 3.9, PyTorch 2.1.0) | README |
| "Experimental" | ⚠️ Mais que experimental: **sem manutenção desde mar/2025** | `gh api` |
| "Não incluir no pipeline comercial padrão" | ✅ concordo, e por isso o anel é evitar | — |

## Quando usar

- Não há uso comercial. No máximo, um experimento pessoal de ambientação que nunca será publicado.

## Quando não usar

- Em qualquer vídeo da Async, de cliente ou de perfil monetizado.
- Para "música grátis": o custo é jurídico.

## Alternativas

- Trilha de biblioteca com licença clara para o uso (comercial, redes sociais), registrando a licença de cada faixa.
- Música própria ou encomendada.
- Gerador de música comercial com termos que cubram o uso: não avaliei nenhum nesta ficha. [INCERTO]

## Riscos e custos

- **Licença:** CC BY-NC 4.0 nos pesos. Publicar música gerada num vídeo comercial é o caso que a licença proíbe. Não é parecer jurídico.
- **Manutenção:** projeto de pesquisa parado e com dependências antigas.

## Ver também

- [[kokoro-tts]] · [[elevenlabs]] · [[remotion]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/facebookresearch/audiocraft](https://github.com/facebookresearch/audiocraft): README, `LICENSE`, `LICENSE_weights`, `model_cards/MUSICGEN_MODEL_CARD.md`, commits (via `gh api` em 2026-11-26)
- [huggingface.co/facebook/musicgen-small](https://huggingface.co/facebook/musicgen-small) (e `-large`, `-melody`): licença dos pesos (2026-11-26)
- [pypi.org/project/audiocraft](https://pypi.org/project/audiocraft/): versão 1.3.0 (2026-11-26)
