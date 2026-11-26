---
titulo: "Handy — ditado por voz offline no desktop (concorrente do OpenWhispr)"
resumo: "Aperta o atalho, fala, e o texto cola no app ativo; Whisper ou Parakeet V3 locais, CLI de controle e hook que reescreve o texto antes de colar. MIT, ~40 mil estrelas, ativo. Faz o mesmo que o OpenWhispr, já adotado: evitar enquanto o OpenWhispr servir."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, voz, ditado, prompt]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: produtividade
natureza: ferramenta
quando_usar: "Reavaliar só se o OpenWhispr falhar num ponto concreto que o Handy resolve: hook de pós-processamento local (ex.: transformar a fala em pedido técnico antes de colar), controle por CLI para outro atalho/daemon, ou se o OpenWhispr parar de ser mantido. Aí trocar, não somar."
quando_nao_usar: "Instalado ao lado do OpenWhispr (dois apps disputando atalho, microfone e área de transferência); para reunião ou legenda longa (não é a função dele); comandos de terminal ditados sem conferir antes do Enter."
pre_requisito: "Uma falha registrada do OpenWhispr que o Handy resolva."
---

# Handy

> **Radar: ⛔ evitar (redundante).** Produto bom e saudável, mas é o mesmo gesto do [[openwhispr]], que já está adotado para ditar prompts e notas. Dois apps de ditado só brigam por atalho e microfone. Alternativa: continuar com o OpenWhispr; reavaliar o Handy se ele falhar.

## O que é

`cjpais/Handy` (site handy.computer). App desktop de fala para texto: segura (ou toca) um atalho, fala, solta, e o texto é colado no campo ativo. Tudo local: VAD Silero e modelos **Whisper** (Small/Medium/Turbo/Large, com GPU) ou **Parakeet V3** (otimizado para CPU, com detecção automática de idioma). Windows, macOS e Linux. Dados da API do GitHub em 2026-11-26:

- Licença **MIT**; criado em 2025-02-13; ~40,3 mil estrelas, ~3,8 mil forks; ~194 contribuidores (contagem da API, com anônimos); release `v0.10.2` em 2026-11-24.
- **App Tauri** (artefatos assinados com o formato de atualização do Tauri, README).
- **CLI (beta)** para controlar a instância aberta: `--toggle-transcription`, `--toggle-post-process`, `--cancel`, e flags de inicialização.
- **Hook de transcrição** (macOS e Linux): executável em `hooks/transcription` na pasta de dados do app recebe o texto no stdin, **depois** do pós-processamento por LLM, e o que sair no stdout é colado; falha ou mais de 30 s cola o original.
- Instalação: release oficial, `brew install --cask handy` ou winget (cask e winget **não** são mantidos pelos autores).

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Gratuito e open source | Confere (MIT) |
| Aplicação Tauri, hooks e código extensível | Confere; o hook é só macOS/Linux |
| "Não presumir API de produção" | Correto: há CLI de controle (beta), não API |
| Alternativas: Wispr Flow, ditado do macOS, Superwhisper | O relatório **não cita o OpenWhispr**, que já está adotado no vault e faz o mesmo |
| "Instalar e comparar com ditado nativo antes de assinar concorrente" | Não se aplica: não há assinatura a evitar, o OpenWhispr é grátis e MIT |
| Português | Whisper é multilíngue; a lista de idiomas do Parakeet V3 não foi conferida [INCERTO] |

## Quando usar

- Nenhum uso hoje. Ver `quando_usar` para o gatilho de troca.

## Quando não usar

- Junto com o OpenWhispr.
- Para transcrever reunião (o OpenWhispr faz; para notas de reunião, ver [[anarlog]]).

## Riscos e custos

- Pede permissão de microfone e acessibilidade (para colar), como qualquer ditado.
- Problemas conhecidos documentados no README: área de transferência restaurada antes da colagem em alguns apps, atalho `fn` em teclado de terceiros, Wayland.

## Ver também

- [[openwhispr]] · [[anarlog]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/cjpais/Handy](https://github.com/cjpais/Handy): README, LICENSE, API do GitHub, lidos em 2026-11-26
- [github.com/OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr): API do GitHub (MIT, ~12,3 mil estrelas, push em 2026-11-26), para confirmar que o adotado segue ativo
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Handy
