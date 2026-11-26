---
titulo: "Plane — gestão de projetos open source (alternativa a Jira e Linear) com MCP oficial"
resumo: "Issues, ciclos, módulos, views e páginas, em AGPL-3.0, com nuvem grátis até 12 usuários e MCP oficial (MIT). Hoje somaria ao GitHub Issues/Projects e ao TASKS.md do Orquestra: avaliar só se o orquestrador precisar de estado de tarefa fora do repositório ou um cliente pedir board."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, gestao-de-projeto, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "Gatilho: o orquestrador próprio (Orquestra) ou um cliente precisar de fonte de estado de tarefa fora do repositório (vários projetos, pessoas não-dev, ciclos e critérios de aceite consultáveis por API/MCP) e o GitHub Issues/Projects já se mostrar insuficiente num caso concreto. Teste na nuvem Free, num projeto só."
quando_nao_usar: "Ao lado do GitHub Issues/Projects e do fluxo issue → PR para o mesmo projeto (dois lugares para a mesma tarefa); como motor de execução dos agentes; tarefas internas triviais; junto com o OpenProject (escolha um)."
pre_requisito: "Um caso real em que o GitHub Issues não basta; conta na nuvem Free para o teste (self-host só depois, com Postgres, Redis e backup); token de API com escopo de um workspace."
---

# Plane

> **Radar: ⏳ avaliar.** Produto sólido e com MCP oficial, mas a dor que o relatório resolve ("estado de negócio separado das conversas dos agentes") hoje já é coberta pelo GitHub Issues/Projects e, no Orquestra, pelo `TASKS.md`. Entra se o GitHub deixar de bastar num caso concreto.

## O que é

`makeplane/plane` (site plane.so). Gestão de projetos: *work items* (issues), ciclos (sprints), módulos, views salvas, páginas (docs) e analytics. Stack Django + React. Dados da API do GitHub em 2026-11-26:

- Licença **AGPL-3.0**; criado em 2022-11-19; ~63,2 mil estrelas, ~6,5 mil forks; ~188 contribuidores (contagem da API, com anônimos); push no mesmo dia; release `v1.5.1` em 2026-11-25.
- Instalação: Plane Cloud, ou self-host por Docker Compose, Kubernetes ou Docker *all-in-one* (README).
- **MCP oficial** em repositório separado: `makeplane/plane-mcp-server` (MIT, ~374 estrelas, push em 2026-11-25). Autentica por OAuth (HTTP hospedado) ou chave de API (stdio via `uvx`, Python 3.11+); para self-host, `PLANE_BASE_URL`.
- Preços (plane.so/pricing, lido em 2026-11-26): **Free** US$ 0 até **12 usuários**; **Pro** US$ 8/usuário/mês (US$ 6 no anual); **Business** US$ 15 (US$ 13 no anual); Enterprise sob consulta. A página de preços não fala da Community Edition self-host; o README e a licença AGPL indicam que o código é gratuito.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Community Edition AGPL-3.0 gratuita | Confere (LICENSE e API do GitHub) |
| Cloud gratuito até 12 usuários | Confere (plane.so/pricing) |
| API, MCP oficial, Docker e Kubernetes | Confere (README e `plane-mcp-server`) |
| "Edições comerciais e airgapped variam" | Há Business e Enterprise; airgapped não conferido [INCERTO] |
| Fluxo Plane → PO → arquiteto → … → QA "reduz duplicação de contexto" | Hipótese do relatório, sem medição; o próprio relatório marca [PROVÁVEL] |

## Quando usar

- O Orquestra precisar consultar tarefas de vários projetos por API/MCP (critério de aceite, dependências, estado) e o GitHub Issues não servir, por exemplo porque parte das tarefas não mora em repositório.
- Um cliente não-dev precisar acompanhar um board com ciclos, sem conta no GitHub.

## Quando não usar

- No dia a dia do estúdio: o [[fluxo-issue-pr]] com GitHub Projects já liga tarefa, branch e PR sem servidor extra.
- Como motor de execução dos agentes: é registro de estado, não fila.
- Ao lado do [[openproject]]: os dois são gestão de projeto; o Plane é o mais leve, o OpenProject o mais formal (Gantt, horas). Escolha um quando o gatilho aparecer.

## Como usar (se o gatilho aparecer)

1. Criar um workspace na nuvem Free com um projeto só e espelhar as tarefas de uma semana.
2. Ligar o `plane-mcp-server` com chave de API de escopo mínimo e medir: o agente achou o critério de aceite sem ler o repositório? Economizou contexto de verdade?
3. Só depois de duas a quatro semanas úteis pensar em self-host (AGPL: modificar e oferecer como serviço obriga a publicar o código).

## Riscos e custos

- **Duplicidade:** tarefa em dois lugares desatualiza rápido. Defina qual é a fonte da verdade antes de começar.
- **Self-host:** Postgres, Redis, armazenamento de arquivos e migrações a cada versão (release frequente).
- **Licença AGPL:** uso interno sem modificar é tranquilo; integrar por API não obriga a abrir o seu código, mas modificar e oferecer a terceiros sim. Não é parecer jurídico.

## Ver também

- [[openproject]] · [[fluxo-issue-pr]] · [[orquestradores-de-agentes]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/makeplane/plane](https://github.com/makeplane/plane): README, LICENSE, API do GitHub (estrelas, forks, contribuidores, release), lidos em 2026-11-26
- [github.com/makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server): README, lido em 2026-11-26
- [plane.so/pricing](https://plane.so/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Plane
