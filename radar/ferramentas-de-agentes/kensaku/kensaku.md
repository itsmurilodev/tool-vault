---
titulo: "Kensaku — busca local no conteúdo dos arquivos (texto, OCR, significado) com CLI e MCP só leitura"
resumo: "Launcher de busca MIT (Rust + Tauri, Yash Jangid, 1 mês, v1.0.20) que indexa nome, texto dentro de PDF/Office/código e texto de imagens, com busca por significado local e servidor MCP só leitura. No Mac ainda não é assinado nem notarizado, e o agente já tem rg e o Obsidian para o vault. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, busca, contexto, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: você ou um agente perdendo tempo para achar algo pelo conteúdo fora de repositório de código, em PDF escaneado, captura de tela, .docx ou log (material da faculdade, documento de cliente, prints de erro), onde rg e a busca do Obsidian não leem. Aí testar o CLI (`kensaku-cli search --json`) numa pasta escolhida, antes do MCP."
quando_nao_usar: "Dentro de repositório de código (rg e o próprio agente bastam, e o Kensaku não entende estrutura); em pasta com segredo, dado de cliente sob sigilo ou .env (o que o MCP devolve vai para o provedor do modelo); como busca corporativa com permissão por usuário; enquanto o build de macOS não for notarizado, se a única forma for liberar em 'Abrir mesmo assim'."
pre_requisito: "Dor de busca por conteúdo fora de repo; lista de pastas a indexar e a excluir; ler o install.sh antes (`--dry-run`) ou baixar o binário da release; aceitar build sem notarização no macOS."
---

# Kensaku

> **Radar: ⏳ avaliar.** Bem feito e privado (índice local, sem conta nem telemetria), mas resolve uma dor que não está registrada: o código o agente já acha com rg, e o vault com a busca do Obsidian. Vale quando a busca for em PDF escaneado, print ou documento de Office.

## O que é

`yjid/kensaku`, de Yash Jangid. Launcher de busca (Rust + Tauri) para Windows, macOS e Linux que busca por nome, texto dentro de arquivos (PDF, Office, e-mail, ebooks, 50+ formatos de código e dados), texto em imagens por OCR (PP-OCRv6 local, Tesseract como reserva) e por significado (modelo local, opcional), com linguagem de consulta (`ext:pdf modified:30d`, `content:"timeout"`). Traz `kensaku-cli` com `search --json` e `mcp` (servidor MCP só leitura). Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-10-24; **1.929 estrelas, 126 forks, 19 contribuidores**, 9 issues abertas; push em 2026-11-25.
- Licença **MIT**. Última release **v1.0.20** (2026-11-25), com binários para macOS (aarch64 e universal), Windows e Linux.
- Privacidade segundo o README: consultas e conteúdo não saem da máquina; saídas de rede só para checar atualização e baixar OCR ou modelo; pula arquivos ocultos, pastas de build e chaves `.pem`/`.key` por padrão. O índice guarda o texto extraído: não sincronizar em pasta compartilhada.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| MIT; macOS, Windows e Linux | Sim | README, `gh api` |
| Busca textual, semântica, OCR e filtros; CLI e MCP de leitura; sem LLM para buscar | Sim (a interpretação de frases é compilada localmente, sem modelo; a busca por significado usa um modelo de embedding local) | README, `docs/USAGE.md` |
| `kensaku-cli search "docker error" --json`, `kensaku-cli mcp` | Sim | README |
| Windows mais testado; macOS precisa de validação | Sim. Mais: os builds de macOS **não são assinados nem notarizados** (o primeiro uso pede "Abrir mesmo assim") | README, "Good to know" |
| Versão 1.0.20 | Sim (2026-11-25) | releases |
| MCP de leitura não impede transmissão ao provedor | Correto: o resultado da busca entra no contexto do modelo | inferência, README |

## Quando usar

- Achar um PDF escaneado, um print com mensagem de erro ou um `.docx` pelo que está escrito dentro, em pastas fora de repo.
- Dar ao agente uma busca por conteúdo numa pasta de documentos específica, pelo CLI com `--json`, sem abrir arquivos um a um.

## Quando não usar

- Em código: rg é mais exato e não indexa nada; para estrutura, ver [[mapas-de-codigo-para-agentes]].
- Em pasta com dado sensível (ERP Dias do Canto é escritório de advocacia; documentos de cliente): o índice guarda o texto e o MCP repassa trechos ao modelo.
- Para o vault: o Obsidian e o rg já fazem isso.

## Como usar

1. Não instalar agora. Com o gatilho, baixar o binário da release (ou ler o `install.sh` com `--dry-run`).
2. Indexar uma pasta só, com exclusões explícitas.
3. Testar pelo `kensaku-cli search ... --json` antes de ligar o MCP; ligar o MCP só no cliente que precisa.

## Riscos e custos

- **Instalação:** `curl … | sh` por padrão; macOS sem notarização. Ler o script e a origem antes.
- **Maturidade:** 1 mês e já em "1.0", com releases quase diárias.
- **Dado:** o índice contém texto extraído de tudo que você aponta; disco e CPU no primeiro scan e no OCR.

## Ver também

- [[mapas-de-codigo-para-agentes]] · [[context7]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/yjid/kensaku](https://github.com/yjid/kensaku): README, `docs/USAGE.md`, releases v1.0.18–v1.0.20 (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.1, tratado como dado
