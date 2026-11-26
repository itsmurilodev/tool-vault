---
titulo: "AnyModelBot — time de bots com memória, workspace e computer use, pago por token via Modelflare ou chave de API"
resumo: "App MIT (Windows, macOS, Linux, Docker) da Modelflare com bots persistentes que leem e escrevem arquivos, rodam comandos e operam o computador, acessíveis por WeChat, Feishu, Telegram, Slack e Discord. Cobra por token (Modelflare ou chave oficial), não usa suas assinaturas de Claude Code e Codex, e concorre com o OpenMausBot em teste. Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, bots, computer-use]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Reavaliar só se o OpenMausBot falhar no teste e você precisar de bots que não dependam de CLIs instalados (rodando em Docker num VPS isolado), aceitando pagar por token com chave oficial de API; ou como referência de interface para o Orquestra (níveis de permissão por bot, orçamento por tarefa e regra, fila 'precisa de você')."
quando_nao_usar: "No seu Mac de trabalho com computer use ligado (o padrão executa clique e digitação sem pedir); ao lado do OpenMausBot ou do Grok Bot; com dado de cliente passando pela Modelflare (guarda log das requisições); para delegar entre bots sem conta Modelflare (a delegação exige os modelos dela); esperando usar Ollama ou LM Studio (não estão na lista de provedores)."
pre_requisito: "OpenMausBot reprovado no teste; chave oficial de API com limite de gasto; VPS ou contêiner isolado sem seus logins; porta 3600 só em 127.0.0.1."
---

# AnyModelBot

> **Radar: ⛔ evitar.** Faz o mesmo papel do [[openmausbot]] (bot que você aciona pelo chat e que trabalha nos seus arquivos), mas paga por token em vez de usar suas assinaturas de Claude Code e Codex, empurra a Modelflare como gateway e liga o computer use em modo automático. Enquanto o OpenMausBot estiver em teste, não some outro bot.

## O que é

`modelflare-ai/AnyModelBot`, da Modelflare (organização criada em 2026-03, EUA), que vende um gateway de modelos pago por uso. App Electron com backend Node/TypeScript, SQLite e runtime de agente baseado no DeepSeek Harness; computer use pelo Cua Driver. Cada bot tem persona, modelo, workspace, memória e três níveis de permissão (só leitura, workspace, permissão total). README em chinês. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-10-27; **5.003 estrelas, 121 forks, 7 contribuidores**, 2 issues abertas; push em 2026-11-26.
- Licença **MIT**. Última release **v0.1.49** (2026-11-26).
- Modelos: pela Modelflare (login, pago por uso) **ou** por chave oficial de OpenAI, Anthropic, Gemini, xAI, DeepSeek, Kimi, GLM, Qwen, MiniMax e Mistral, que vai direto ao fornecedor. Geração de imagem e vídeo, e a delegação entre bots, só pela Modelflare.
- Canais: WeChat, Feishu, Telegram, Slack, Discord (só conversa individual).

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| MIT, Docker, computer use | Sim | `gh api`, README |
| Imagem `ghcr.io/modelflare-ai/anymodel-bot`, porta 3600 só em localhost | Sim (o README manda não expor a 3600; o console exige token) | README |
| Versão 0.1.49 | Sim (2026-11-26) | releases |
| Computer use no macOS em beta | Sim. O relatório não diz que o **padrão é executar sem pedir**; só o modo "perguntar antes de mudar a interface" pede aprovação por clique | README |
| Delegação entre bots depende da Modelflare | Sim: exige login e modelos Modelflare dos dois lados | README |
| Ollama/LM Studio não confirmados | Correto: não aparecem na lista de provedores | README |
| "Local-first não é IA local" | Correto: prompts, arquivos lidos e resultados de ferramenta vão ao fornecedor; via Modelflare, ela guarda log das requisições | README, seção de dados |
| MCP próprio | **Contraditório no README:** a seção de recursos diz que dá para adicionar MCP próprio; o roadmap diz que "por enquanto só os conectores embutidos" | README |
| O relatório não diz | Pastas de tarefa sem uso por 30 dias são **apagadas sozinhas**, sem perguntar; orçamento padrão de US$ 1 por tarefa e US$ 0,10 por execução de regra (US$ 3/mês) | README |

## Quando usar

- Não usar agora. A única utilidade concreta é como **referência de interface** para o Orquestra: três níveis de permissão por bot, orçamento por tarefa e por regra, modo "observar antes de executar" para regras, e uma fila única de "precisa de você".

## Quando não usar

- No Mac de trabalho com computer use automático.
- Para código: o OpenMausBot roda seus CLIs (Claude Code, Codex) na pasta do repo e devolve PR; o AnyModelBot usa outro runtime e cobra token à parte.
- Com dado de cliente via Modelflare.

## Como usar

1. Se um dia reavaliar: Docker num VPS isolado, porta só em `127.0.0.1`, chave oficial com limite de gasto, bot em "workspace", computer use em "perguntar antes".

## Riscos e custos

- **Custo recorrente por token**, além das assinaturas que você já paga.
- **Computer use automático** por padrão; ler a tela nunca pede aprovação.
- **Gateway com log** (Modelflare) e ecossistema voltado a WeChat e Feishu.
- **Apagamento automático** de pastas de tarefa após 30 dias.
- **Maturidade:** 1 mês, versão 0.1.x, 7 contribuidores.

## Ver também

- [[orquestradores-de-agentes]] · [[openmausbot]] · [[openbot-nightly]] · [[agent-autoloop]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot): README (chinês), releases (lidos em 2026-11-26)
- [anymodel.bot](https://anymodel.bot/) citado pelo relatório; não aberto (os dados acima vêm do README)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.3, tratado como dado
