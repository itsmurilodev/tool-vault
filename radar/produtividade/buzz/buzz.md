---
titulo: "Buzz — transcrição e tradução de áudio e vídeo offline, com interface desktop"
resumo: "App desktop MIT (~23 mil estrelas, v1.4.5) sobre Whisper, whisper.cpp e faster-whisper: transcreve arquivos e links do YouTube, exporta SRT/VTT, tem pasta vigiada, CLI e plugins. Sobrepõe o OpenWhispr (adotado) e o whisper-cli do 05-Editor. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, voz, transcricao, legendas, open-source]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "Gatilho: transcrever ou legendar arquivo avulso fora do 05-Editor (aula, entrevista, vídeo de cliente), com revisão visual e exportação SRT/VTT, quando o OpenWhispr não aceitar importar o arquivo; ou lote recorrente pela pasta vigiada."
quando_nao_usar: "Ditado e reunião (é o OpenWhispr, adotado); transcrição do Fluxo 1 do 05-Editor (já usa whisper-cli com palavra a palavra); backend de produto com concorrência; legenda publicada sem revisão de nomes e termos técnicos."
pre_requisito: "Mac Apple Silicon (o Intel parou na 1.4.5) ou Windows/Linux; modelo baixado no próprio app; um arquivo real para testar a qualidade em português."
---

# Buzz

> **Radar: ⏳ avaliar.** Bom utilitário, mas você já tem duas formas de transcrever: o [[openwhispr]] para ditado e reunião, e o `whisper-cli` dentro do 05-Editor. O Buzz só entra se aparecer arquivo avulso que nenhum dos dois resolve com conforto.

## O que é

`chidiwilliams/buzz`, de Chidi Williams. App desktop (Qt) que transcreve e traduz áudio e vídeo **offline**. Segundo o README: arquivo ou link do YouTube; transcrição ao vivo do microfone; separação de voz antes de transcrever; identificação de quem fala; backends Whisper, whisper.cpp (com Vulkan) e Hugging Face; CUDA e Apple Silicon; exportação TXT, SRT e VTT; visualizador com busca; **pasta vigiada**; **CLI**; plugins (resumo por IA, redimensionar legenda).

Dados via `gh api` em 2026-11-26: **MIT**, 23.107 estrelas, 1.719 forks, ~51 contribuidores, criado em 2022-09, push no mesmo dia. Última release estável **v1.4.5 (2026-08-23)**; a 1.4.6 é citada no README como "quando for lançada". O Mac passou a exigir Apple Silicon (o Intel parou na 1.4.5). Os downloads de macOS e Windows ficam no **SourceForge**, e o instalador do Windows **não é assinado** (README). Também há Flatpak, Snap e `pip install buzz-captions` (Python 3.12).

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Transcrição e tradução com Whisper, offline, importação de mídia, SRT/VTT, ao vivo, plugins | ✅ | README |
| CLI | ✅ | README, documentação |
| Gratuito para processamento local | ✅ MIT | `gh api` |
| Alternativas faster-whisper e whisper.cpp para backend | ✅ e o próprio Buzz usa os dois como backend | README |
| Veredito "Adotar como utilitário de conteúdo" | ❌ para o seu contexto: sobrepõe o OpenWhispr (adotado) e o whisper-cli do 05-Editor. Fica em avaliar | radar |

## Quando usar

- Arquivo avulso fora do 05-Editor que precisa de legenda revisável (SRT/VTT) e o OpenWhispr não importa. [INCERTO]: não conferi se o OpenWhispr transcreve arquivo importado; confira isso primeiro.
- Lote de gravações (aulas, entrevistas) pela pasta vigiada.

## Quando não usar

- No 05-Editor: o Fluxo 1 já transcreve com `whisper-cli` (large-v3-turbo, palavra a palavra) e o [[whisperx]] está em teste para bordas. Trocar por Buzz não resolve dor nenhuma.
- Ditado e reunião: [[openwhispr]].
- Como serviço de backend: é app desktop.

## Como usar

1. No gatilho, baixar a release pelo link do README e conferir a origem (SourceForge).
2. Testar com um arquivo real em português e um modelo `large-v3-turbo`; revisar nomes e termos técnicos antes de publicar.

## Riscos e custos

- **Distribuição:** binários no SourceForge e instalador Windows sem assinatura. Baixar só pelo link do README.
- **Custo:** zero. Modelos grandes pesam em RAM e tempo.
- **Privacidade:** local por padrão. O plugin de resumo por IA pode chamar API externa. [INCERTO]: não li o código dos plugins.

## Ver também

- [[openwhispr]] · [[whisperx]] · [[whisper-cpp]] · [[faster-whisper]] · [[cap]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/chidiwilliams/buzz](https://github.com/chidiwilliams/buzz): README, releases, metadados (via `gh api` em 2026-11-26)
- [chidiwilliams.github.io/buzz](https://chidiwilliams.github.io/buzz/): documentação (link do README)
