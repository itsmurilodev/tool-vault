---
titulo: "Categoria — Plataformas de agentes"
resumo: "Página-guia de onde e como os agentes rodam: worktree local, Claude Code na nuvem, claude-code-action no GitHub, orquestradores em duas camadas (mesa de trabalho: Maestri em teste, Orca em avaliação; bots assíncronos: OpenMausBot em teste, Grok Bot em avaliação) e o Cursor Cloud Agents, fora por redundância. Frameworks (LangGraph em avaliar; CrewAI e AutoGen fora) e bots que concorrem com o OpenMausBot (Agentes Chat, Agent Autoloop, AnyModelBot)."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, categoria, agentes]
status: ativo
atualizado: 2026-11-26
---

# Plataformas de agentes

> **Em uma frase:** onde o agente trabalha (sua máquina, uma VM na nuvem ou o GitHub) e quando vale tirar ele da sua máquina.

## 🧠 A ideia em linguagem simples

Editar código em paralelo é fácil: cada agente fica numa cópia dos arquivos (git worktree). O que trava é **verificar** em paralelo, porque cada agente precisa subir o próprio app e o próprio banco, e na sua máquina as portas e o banco colidem. É aí que uma VM na nuvem vale a pena. Você **já tem** isso no Claude Code e no Codex. Cursor Cloud Agents e Grok Bot fazem coisa parecida, mas seriam plataformas extras.

> 💡 **Analogia:** worktree é dar uma mesa para cada marceneiro na mesma oficina, dividindo a serra. A nuvem é dar uma oficina inteira para cada um. Para desenhar, a mesa basta. Para testar a peça montada, a serra compartilhada vira fila.

## 🗺️ Onde cada coisa roda

```mermaid
flowchart TD
    subgraph LOCAL["Sua máquina"]
        W["Worktree por sessão<br/>(app desktop do Claude Code)"]
    end
    subgraph NUVEM["Nuvem (VM por tarefa)"]
        CC["Claude Code na nuvem"]
        CX["Codex cloud"]
    end
    subgraph GH["GitHub"]
        ACT["claude-code-action<br/>(issue com label)"]
    end
    subgraph ORQ["Orquestradores (escolha 1)"]
        MA["Maestri (testar)"]
        OR["Orca (avaliar)"]
    end
    subgraph BOTS["Bots assíncronos (escolha 1)"]
        OM["OpenMausBot (testar)"]
        GB["Grok Bot (avaliar)"]
    end
    subgraph FORA["Fora do stack hoje"]
        CUR["Cursor Cloud Agents"]
    end
```

## 📋 Itens da categoria

| Plataforma | Radar | Quando usar | Ficha |
| --- | --- | --- | --- |
| Maestri | 🧪 testar | Papéis que conversam (implementa + revisa) ou experimento num floor isolado; orquestrador único | [[maestri]] |
| Orca | ⏳ avaliar | Só se o Maestri não bastar: Windows/Linux, open source, issue → worktree, celular | [[orca]] |
| OpenMausBot | 🧪 testar | Delegar pelo chat ou celular (código que volta como PR, vídeo, suporte, rotina), com nível Ask | [[openmausbot]] |
| Claude Code na nuvem | ⏳ avaliar | 2+ tarefas verificando o app ao mesmo tempo, ou tarefa longa com você fora | [[claude-code-na-nuvem]] |
| claude-code-action | ⏳ avaliar | Agente disparado por issue quando **você** aplica a label | [[claude-code-action]] |
| Cursor Cloud Agents | ⛔ evitar | Só se a Cursor virar seu ambiente principal | [[cursor-cloud-agents]] |
| OpenBot (CopilotKit) | ⏳ avaliar | Cliente que quer colegas de IA internos com política, aprovação e auditoria (white-label) | [[openbot-copilotkit]] |
| OpenBot (Nightly Labs) | ⛔ evitar | Só se o OpenMausBot falhar, num VPS isolado e com licença comercial | [[openbot-nightly]] |
| Grok Bot | ⏳ avaliar | Plano B do OpenMausBot: código delegado que precisa rodar com o Mac desligado | [[grok-bot]] |
| Agentes Chat | ⏳ avaliar | Só se o OpenMausBot falhar em canal compartilhado, aprovação ou orçamento por agente; hoje, ler os ADRs | [[agentes-chat]] |
| Agent Autoloop | ⏳ avaliar | Referência de desenho para o Orquestra; ferramenta só se o OpenMausBot falhar em tarefa por evento | [[agent-autoloop]] |
| LangGraph | ⏳ avaliar | Backend de cliente com fluxo durável e aprovação humana; LangGraph.js | [[langgraph]] |
| AnyModelBot | ⛔ evitar | Concorre com o OpenMausBot; paga por token e computer use automático | [[anymodelbot]] |
| CrewAI | ⛔ evitar | Só manutenção de cliente que já usa; alternativa LangGraph | [[crewai]] |
| AutoGen | ⛔ evitar | Arquivado; só para estudar padrões. Alternativa LangGraph | [[autogen]] |

## 🧭 Como decidir onde rodar

```mermaid
flowchart TD
    Q0{"Precisa de credencial<br/>de produção?"} -- "sim" --> X["Nenhum: reveja a tarefa"]
    Q0 -- "não" --> Q1{"Quantas tarefas precisam<br/>subir o app ao mesmo tempo?"}
    Q1 -- "1 ou 2" --> L["Worktree local + Portless"]
    Q1 -- "2 ou mais" --> N["Claude Code na nuvem"]
    Q1 -- "tarefa longa, você fora" --> N
    Q2{"O trabalho começa<br/>numa issue triada?"} -- "sim" --> A["claude-code-action<br/>(label aplicada por você)"]
```

## 🔗 Análises da categoria

- [[agentes-em-nuvem-vs-worktrees]]: comparação completa entre local e nuvem.
- [[orquestradores-de-agentes]]: as três camadas de orquestração (nativo, código, assistente pessoal) e qual usar quando.
- [[portless]]: domínios locais por serviço, que resolve portas em worktree.
- Voltar ao [[catalogo-do-radar]] · [[como-usar-o-radar]]
