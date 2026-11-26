---
titulo: "Anarlog (ex-Hyprnote) — notas de reunião local-first, sem bot na chamada"
resumo: "Captura o áudio do próprio computador, transcreve no Mac (Parakeet, Apple Speech ou whisper.cpp), resume com o LLM que você escolher e guarda tudo em SQLite local; Free inclui API local, CLI, MCP e webhooks. MIT (com pasta enterprise comercial). Concorre em parte com o OpenWhispr adotado: avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, reuniao, transcricao, voz, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "Gatilho: reuniões de requisito ou de cliente passarem a ser recorrentes e a transcrição do OpenWhispr não bastar porque falta o passo seguinte (nota estruturada com decisões e pendências, busca entre reuniões, MCP para o agente consultar). Teste no Mac numa reunião real com consentimento de todos, com transcrição e LLM locais."
quando_nao_usar: "Gravar sem avisar os participantes; reunião de cliente com transcrição ou LLM em nuvem sem análise de privacidade; como segundo transcritor ao lado do OpenWhispr só para transcrever (já está adotado para isso); usar o código de enterprise/ sem licença comercial."
pre_requisito: "Mac Apple Silicon (as opções locais de transcrição exigem); consentimento registrado dos participantes; teste de qualidade em português antes de confiar (Parakeet não confirma o idioma na doc)."
---

# Anarlog

> **Radar: ⏳ avaliar.** Bom desenho (sem bot, local, MIT, MCP no plano grátis), mas a parte "transcrever reunião" já está coberta pelo [[openwhispr]]. O ganho do Anarlog é o que vem depois da transcrição; só vale quando essa falta doer.

## O que é

`fastrepl/anarlog` (site anarlog.so), mantido pela fastrepl. **Nome:** o projeto começou como **Hyprnote**, usou por pouco tempo o nome **char** e agora se chama **anarlog**; o time constrói outro app chamado char (char.com), que **não** é este repositório. `fastrepl/hyprnote` redireciona para `fastrepl/anarlog`. O nome do relatório está certo.

Dados da API do GitHub em 2026-11-26: ~10 mil estrelas, ~850 forks, ~48 contribuidores (contagem da API, com anônimos); criado em 2024-12-09; release `desktop_v1.4.36` em 2026-11-25 (releases a cada uma ou duas semanas).

- **Licença:** aplicativo comunitário **MIT**; componentes em `enterprise/` sob licença comercial (`LICENSE.enterprise`; fronteira em `LICENSING.md`). Um repositório antigo da fastrepl informa que a troca GPL → MIT aconteceu na renomeação de abril de 2026.
- **Como funciona:** captura o áudio do dispositivo (nada entra na lista de participantes), transcreve e guarda sessões, notas e transcrições em **SQLite local**; exporta Markdown. Transcrição e LLM são configurados separadamente: local, chave própria, servidor compatível com OpenAI (Ollama, LM Studio) ou a nuvem deles (Soniox e Claude Sonnet via OpenRouter, no Pro).
- **Transcrição local** (docs.anarlog.so/models-and-providers, lido em 2026-11-26): Soniqo Parakeet (streaming e batch, Apple Silicon, "25 línguas europeias", sem listar quais), Apple Speech (macOS 26; **suporta português**, um idioma por vez) e arquivo whisper.cpp `.bin` (Apple Silicon). Diarização local pelo Parakeet Batch.
- Stack: Tauri v2 (React/TypeScript + Rust); há CLI e servidor MCP em `apps/cli` e uma skill em `skills/anarlog`.
- Preços (anarlog.so/pricing, lido em 2026-11-26): **Free** US$ 0 com transcrição local ilimitada, chaves próprias, chat, exportação e **API local, CLI, MCP e webhooks**; **Pro** US$ 14/pessoa/mês ou US$ 140/ano (nuvem, sync E2EE, gravação agendada, identificação melhor de falantes, compartilhamento); Enterprise sob consulta. Teste de 30 dias do Pro.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Sem bot participante; transcrição local ou externa; SQLite; exportação | Confere (README) |
| MIT para a aplicação comunitária | Confere; há pasta `enterprise/` comercial |
| Free com transcrição local e interfaces de automação | Confere (API local, CLI, MCP e webhooks no Free) |
| Pro US$ 14/pessoa/mês ou US$ 140/ano | Confere |
| Validar português e diarização | Correto: Apple Speech tem português; Parakeet não lista o idioma [INCERTO]; diarização local existe, qualidade não testada |
| Fluxo reunião → Twenty → Plane → Documenso com n8n | Sugestão do relatório; nenhuma dessas peças está adotada no vault |

## Quando usar

- Reuniões de levantamento com cliente (skill `levantamento-requisitos`) em que você quer a nota com decisões e pendências pronta, e o agente consultando por MCP depois.

## Quando não usar

- Só para transcrever: o [[openwhispr]] já transcreve reunião localmente e identifica falantes.
- Com nuvem (Pro, Soniox, OpenRouter) em conversa de cliente sem análise de privacidade.
- No PC Windows: as opções locais da doc são para Mac.

## Como usar (se o gatilho aparecer)

1. Instalar pelo download oficial no Mac e configurar transcrição local (Apple Speech em português, ou testar Parakeet) e LLM local ou chave própria.
2. Avisar os participantes e gravar uma reunião real; comparar a transcrição com a do OpenWhispr na mesma gravação.
3. Se ficar, manter só um dos dois para reunião.

## Riscos e custos

- **Consentimento e LGPD:** voz é dado pessoal; gravar sem ciência é o risco principal.
- **Nuvem opcional:** fácil de ligar sem perceber; confira em Settings → Transcription/Intelligence qual provedor está ativo.
- **Mudança de nome e de licença recentes:** o time já trocou de nome duas vezes e foca outro produto (char); acompanhar se o Anarlog continua mantido.

## Ver também

- [[openwhispr]] · [[handy]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/fastrepl/anarlog](https://github.com/fastrepl/anarlog): README, LICENSE, API do GitHub (e redirecionamento de `fastrepl/hyprnote`), lidos em 2026-11-26
- [docs.anarlog.so/models-and-providers](https://docs.anarlog.so/models-and-providers), lido em 2026-11-26
- [anarlog.so/pricing](https://anarlog.so/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Anarlog
