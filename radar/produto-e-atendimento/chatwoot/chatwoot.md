---
titulo: "Chatwoot — central de atendimento omnichannel open source"
resumo: "Inbox único para WhatsApp, Instagram, e-mail e chat do site, em MIT (exceto a pasta enterprise). É exatamente o núcleo do inbox previsto no AsyncHub, então entra num ADR de construir ou integrar antes da primeira linha."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, open-source, atendimento, asynchub]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Antes de construir o inbox de WhatsApp e Instagram do AsyncHub: entra como opção no ADR de construir ou integrar."
quando_nao_usar: "Se o inbox for o diferencial do AsyncHub (aí serve só de referência); self-host sem decisão registrada em ADR."
pre_requisito: "ADR com a skill decisao-arquitetural; se integrar, servidor para Rails + Postgres + Redis + Sidekiq."
---

# Chatwoot

> **Radar: ⏳ avaliar.** É o item de maior impacto de produto da lista: pode economizar meses no AsyncHub, ou servir de livro-texto.

## O que é

`chatwoot/chatwoot` (39 mil estrelas, desde 2019). Central de atendimento com caixa única para chat do site, e-mail, Facebook, **Instagram, WhatsApp**, Telegram e SMS. Tem atribuição automática, campanhas e o agente de IA *Captain*. A licença é **MIT, exceto a pasta `enterprise/`**. **[INCERTO]** Não verifiquei quais recursos ficam no `enterprise/`.

## Quando usar

- Na decisão do inbox multi-agente do AsyncHub ([[app-asynchub]]). Registre um ADR com três opções:
  - **(a) construir;**
  - **(b) integrar o Chatwoot self-hosted** via API e webhooks;
  - **(c) usar o Chatwoot como referência** de modelo de dados.

## Quando não usar

- Se o inbox for o diferencial competitivo do AsyncHub. Nesse caso, construa e use o Chatwoot como referência.
- Em self-host sem ADR: é mais um servidor (Rails, Postgres, Redis, Sidekiq) para atualizar e fazer backup, numa stack diferente da sua (TS e Supabase).

## Como usar

1. Rode a skill `decisao-arquitetural` com as três opções acima.
2. Se a decisão for integrar: suba local com Docker, conecte um número de teste da WhatsApp Cloud API e meça o que falta para o AsyncHub.
3. Confira o que está em `enterprise/` antes de depender de um recurso.

## Cruzamento com a pesquisa de 2026-11-26

O relatório "20 ferramentas para software, IA e automação" põe o Chatwoot em prioridade alta ("alta prioridade comercial; validar piloto antes de vender") e sugere vender atendimento inteligente: canais → Chatwoot → agente/n8n ou humano → Twenty/ERP. Conferido na fonte em 2026-11-26:

| Afirmação do relatório | Verificado |
| --- | --- |
| Community Edition grátis | Confere (self-hosted, US$ 0) |
| Premium Support US$ 19 e Enterprise US$ 99 por atendente/mês | Confere na página de planos self-hosted. **O que fica no pago** (resolve o [INCERTO] acima): o Community **não** tem Captain AI, chamadas de voz, marca própria, capacidade por atendente, papéis e permissões, SSO/SAML, SLA e logs de auditoria. Premium (US$ 19) traz IA, voz, marca, capacidade, papéis e suporte; Enterprise (US$ 99) soma SSO/SAML, SLA e auditoria |
| Infra inicial: 4 GB de RAM e 2 CPUs | **Parcial:** a doc oficial diz 4 GB de RAM como mínimo obrigatório e **4 núcleos** como mínimo recomendado (até 10 mil conversas/dia), Postgres com 5 a 10 GB e pelo menos 1 GB de swap para atualizar |
| REST API, webhooks, Docker/Kubernetes, Postgres, Redis | Confere com a ficha (Rails + Postgres + Redis + Sidekiq) |
| "Evitar dependência de integração não oficial de WhatsApp" | Cautela correta; o caminho do ADR é a WhatsApp Cloud API oficial |

Nuvem (chatwoot.com/pricing, por atendente/mês): Hacker US$ 0 (até 2 atendentes, 500 conversas/mês, só chat ao vivo), Startups US$ 19, Business US$ 39, Enterprise US$ 99. Licença (lida em `LICENSE` e `enterprise/LICENSE`): MIT fora de `enterprise/`; o código de `enterprise/` só pode ir para produção com licença Enterprise válida. Dados atuais (API do GitHub): ~40,6 mil estrelas, ~9,9 mil forks, ~412 contribuidores (com anônimos), release `v4.20.1` em 2026-11-20.

**Efeito na ficha:** anel mantido em avaliar. A ideia do relatório de vender o Chatwoot a clientes é exatamente a decisão "construir, integrar ou estudar" do AsyncHub, que continua pedindo ADR antes; e a IA (Captain) que o relatório usa no pitch está no plano pago, não no Community. A parte "→ Twenty" depende de um CRM que o vault não adotou (o AsyncHub é o CRM previsto).

## Ver também

- [[app-asynchub]] · [[open-source-self-hosted-triagem]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) (README e LICENSE, lidos em 2026-11-09)
- [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot): `LICENSE`, `enterprise/LICENSE`, API do GitHub, lidos em 2026-11-26
- [chatwoot.com/pricing](https://www.chatwoot.com/pricing) e [planos self-hosted](https://www.chatwoot.com/pricing/self-hosted-plans), lidos em 2026-11-26
- [Requisitos de self-host](https://developers.chatwoot.com/self-hosted/deployment/requirements), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Chatwoot
