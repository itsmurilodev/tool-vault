---
titulo: "OpenBot (CopilotKit / open.bot) — workspace self-hosted de 'colegas de IA' com governança para empresas"
resumo: "Template MIT da CopilotKit (criadores do AG-UI) para colegas de IA com computador próprio, em que toda ação passa por política, aprovação e auditoria; usa chave de API de modelo, Docker e o CopilotKit Intelligence (licença separada). Não é para a sua produtividade pessoal: avaliar como base para cliente da Async que queira assistentes internos governados."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, bots, enterprise, white-label]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Cliente da Async (ou o AsyncHub) que quer assistentes de IA internos com login da empresa, permissão por ferramenta, aprovação e auditoria, num template white-label que roda na infraestrutura dele; entra como opção num ADR."
quando_nao_usar: "Para a sua produtividade em código, vídeo ou suporte: usa chave de API paga por token, não suas assinaturas de Claude Code ou Codex, e não roda esses CLIs; projeto sem Kubernetes ou Docker para operar."
pre_requisito: "Pedido real de cliente; ADR com a skill decisao-arquitetural; chave de API de modelo; conta CopilotKit e licença do Intelligence (local grátis, renovada a cada 30 dias; produção paga)."
---

# OpenBot (CopilotKit)

> **Radar: ⏳ avaliar.** Bom produto, público errado para o seu dia a dia. Ele vira opção quando um **cliente** pedir "colegas de IA" para a empresa dele, com auditoria e regras de quem pode fazer o quê.

Não confunda com o [[openbot-nightly]], que tem o mesmo nome e roda os CLIs de código.

## O que é

- Repositório [`CopilotKit/OpenBot`](https://github.com/CopilotKit/OpenBot), da **CopilotKit** (criadores do protocolo AG-UI). Site: open.bot. **Licença MIT** no template.
- Números de 2026-11-15 (API do GitHub): criado em 2026-08-17, ~12,3 mil estrelas, ~58 contribuidores, release `v1.0.3` de 2026-11-14.
- Três partes:
  1. **Frentes de acesso:** Mac, Windows, web, iOS, Android, Slack e Teams.
  2. **Backend:** API, bots embutidos, computador de cada bot, identidade, permissões, política de ação e auditoria. Roda em Docker ou num Helm chart para Kubernetes.
  3. **CopilotKit Intelligence:** conversas duráveis, memória, "Automatic Learning" e governança. **Licenciado à parte**, não é MIT.
- Todo uso de ferramenta pelo bot passa por um gateway que decide contra a sua política, grava uma linha de auditoria e só então age, ou recusa citando a regra.
- **Bots:** qualquer agente que fale AG-UI (LangGraph, Mastra, CrewAI, Pydantic AI, Google ADK, Claude Agent SDK). O template de time traz "General Assistant" e "Knowledge" (responde com base nos documentos da empresa, citando a fonte).
- **Modelos:** OpenAI, Anthropic, Google ou endpoint OpenAI-compatível, sempre por **chave de API**. Não usa assinatura de Claude Code ou Codex nem roda esses CLIs.

## Preço (2026-11-15)

| Item | Preço |
| --- | --- |
| OpenBot pessoal (desktop, dados no seu notebook) | Grátis; o provedor do modelo cobra o uso |
| OpenBot for Business, sem fidelidade | Até US$ 29 por usuário/mês; 5% sobre gasto de modelo acima de US$ 5 mil/mês |
| OpenBot for Business anual (SSO, ambiente sem internet, suporte 24/7) | Sob consulta |
| CopilotKit Intelligence | Developer Edition grátis fora de produção (licença de 30 dias renovável); pago a partir de US$ 49/mês com 10 mil interações |

## Quando usar

- Cliente da Async pede assistente interno para a equipe dele (follow-up de reunião, base de conhecimento, tarefas com aprovação), com login da empresa e registro de tudo que a IA fez.
- Como referência de arquitetura para o copiloto do AsyncHub: gateway de política, aprovação e auditoria por ação.

## Quando não usar

- Para você programar, editar vídeo ou responder suporte: para isso existem [[maestri]] e [[openmausbot]], que usam as suas assinaturas e os seus CLIs.
- Em projeto de cliente sem alguém para operar Docker ou Kubernetes, Postgres e a licença do Intelligence.
- Sem ADR: plataforma de IA com dado de cliente é decisão difícil de reverter.

## Como avaliar quando o gatilho aparecer

1. Rode a versão desktop pessoal com uma chave de API de teste e um bot simples.
2. Escreva uma política de ferramenta e confira se a auditoria registra e a aprovação bloqueia de fato.
3. Calcule o custo real: usuários × US$ 29 + tokens do modelo + Intelligence em produção.
4. Registre a escolha em ADR ([decisao-arquitetural](../../../agentes/skills/decisao-arquitetural/SKILL.md)).

## Riscos e custos

- **Lock-in parcial:** o template é MIT, mas memória e governança dependem do Intelligence, que é licenciado à parte.
- **Custo por token** do modelo, além do plano.
- A configuração de avaliação é single-user: quem alcança a porta é administrador. Só exponha com login configurado.

## Ver também

- [[orquestradores-de-agentes]] · [[openbot-nightly]] · [[openmausbot]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [README de CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) e API do GitHub — 2026-11-15.
- [open.bot/pricing](https://open.bot/pricing) e [copilotkit.ai/pricing](https://www.copilotkit.ai/pricing) — 2026-11-15.
