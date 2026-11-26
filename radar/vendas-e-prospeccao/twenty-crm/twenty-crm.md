---
titulo: "Twenty — CRM open source (AGPL + partes comerciais) com API, webhooks e MCP"
resumo: "CRM moderno em TypeScript (NestJS + React + Postgres + Redis), 61 mil estrelas, self-host grátis no núcleo AGPL e cloud a partir de US$ 9/usuário/mês. Concorre diretamente com o AsyncHub, que é o CRM da própria Async: avaliar, como opção no ADR de construir ou integrar e como referência de modelo de dados."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/vendas-e-prospeccao, crm, open-source, asynchub, agpl]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: vendas-e-prospeccao
natureza: ferramenta
quando_usar: "Gatilho 1: o ADR de construir ou integrar o núcleo de CRM do AsyncHub (contatos, empresas, oportunidades, pipeline) — Twenty entra como opção ao lado de construir. Gatilho 2: a Async tem um processo comercial validado com volume que a planilha ou o quadro não aguentam e o AsyncHub ainda não cobre. Gatilho 3: um cliente pede CRM self-hosted e aceita operar Postgres + Redis."
quando_nao_usar: "Como CRM interno da Async ao mesmo tempo que o AsyncHub é construído (dois CRMs para manter); antes de existir pipeline real; modificar o código do Twenty e oferecer a terceiros pela rede sem publicar as mudanças (AGPL seção 13); usar recursos marcados '@license Enterprise' em produção sem assinatura; como ERP fiscal."
pre_requisito: "ADR com a skill decisao-arquitetural (para o AsyncHub) ou processo comercial validado (para uso interno); para self-host: Docker com server, worker, Postgres 16 e Redis, pelo menos 2 GB de RAM, backup e rotina de upgrade."
---

# Twenty

> **Radar: ⏳ avaliar.** É um CRM bom e muito ativo, mas a pergunta para a Async não é "qual CRM usar", é "o AsyncHub constrói o núcleo de CRM ou integra um". O Twenty é a opção de integrar nesse ADR, do mesmo jeito que o [[chatwoot]] é para o inbox.

## O que é

`twentyhq/twenty` (twenty.com), de Twenty.com, PBC. "The open alternative to Salesforce, designed for AI." Contatos, empresas, oportunidades, objetos e campos personalizados, views, workflows. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2022-12-01; **61.506 estrelas, 10.195 forks, ≈ 807 contribuidores**, push no mesmo dia; release **v2.63.0 em 2026-11-24**.
- **Stack:** monorepo TypeScript; servidor NestJS 12 + TypeORM + GraphQL Yoga + BullMQ; front React 19 + Vite; Postgres 16 e Redis (`packages/twenty-docker/docker-compose.yml`: `server`, `worker`, `db`, `redis`). É a stack mais próxima da sua (TS, Postgres) entre os CRMs open source.
- **Licença (lida em `LICENSE`):** o GitHub mostra `NOASSERTION` porque é mista:
  - **AGPL-3.0** para a maior parte;
  - arquivos marcados `/* @license Enterprise */` estão sob a **Twenty.com Commercial License**: só podem ir para produção com assinatura Enterprise; dá para copiar e modificar para desenvolvimento e teste;
  - **MIT** para o kit de apps (CLI `twenty`, `twenty-sdk`, `twenty-client-sdk`, `create-twenty-app`, `twenty-shared`), `twenty-ui` e os apps de `packages/twenty-apps`;
  - **"Twenty Application Exception"** (permissão adicional da seção 7): um app que só conversa com o Twenty pelas interfaces publicadas (REST, GraphQL, webhooks, manifesto, SDKs) **pode ter licença fechada**; modificar o próprio Twenty continua sob AGPL completo, inclusive a seção 13 (oferecer o código a quem usa pela rede).
- **Integrações:** REST e GraphQL, webhooks, apps em TypeScript, e **MCP oficial** no endpoint `https://<workspace>/mcp`, em cloud e self-host, com OAuth ou API key (docs.twenty.com, user-guide/ai/capabilities/mcp).
- **Preço (twenty.com/pricing, 2026-11-26):** self-host do núcleo open source grátis; cloud **Pro US$ 9** e **Organization US$ 39** por usuário/mês no plano anual (o anual tem 25% de desconto; o valor mensal não aparece na página); **Enterprise a partir de US$ 50 mil/ano**. SSO (SAML/OIDC), permissões por linha e campo, logs de auditoria e domínio próprio começam no Organization; SCIM e single-tenant só no Enterprise. Quais desses recursos são arquivos `@license Enterprise` no self-host: [INCERTO], não mapeei.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório "20 ferramentas" | Confere? |
| --- | --- |
| Contatos, empresas, oportunidades, objetos e campos personalizados, views, workflows | ✅ Coerente com docs e README. |
| REST, GraphQL, webhooks, extensões TypeScript, MCP oficial, self-hosting | ✅ Sim, incluindo MCP em cloud e self-host. |
| "AGPL; community self-host gratuito" | ⚠️ Incompleto: AGPL **com arquivos sob licença comercial**, pacotes MIT e a exceção para apps. "Grátis" vale para o núcleo; recursos Enterprise exigem assinatura em produção. |
| Cloud Pro a partir de US$ 9 e Organization US$ 39/usuário/mês | ✅ Confere (preço do plano anual). Faltou: Enterprise a partir de US$ 50 mil/ano. |
| "Adotar internamente primeiro; depois oferecer integração a clientes" | ❌ Não aplicável sem contexto: a Async **constrói** um CRM (o AsyncHub). Adotar o Twenty internamente agora é manter dois CRMs; vender implantação de Twenty a cliente é vender o concorrente do próprio produto. Decisão vai para ADR, não para "adotar". |
| "Validar Twenty + Chatwoot internamente antes de oferecer atendimento e CRM a clientes" | ⚠️ Os dois são complementares entre si (CRM × inbox), mas **cada um concorre com uma parte do AsyncHub**. Ver abaixo. |
| Alternativas HubSpot, Salesforce, Odoo, EspoCRM, SuiteCRM | Não verifiquei nenhuma. Do radar, a outra referência de modelo de dados é o [[ever-gauzy]] (ERP inteiro, Angular/NestJS, AGPL). |

## Encaixe com Chatwoot e AsyncHub

```text
                 AsyncHub (produto da Async: CRM + inbox + automação)
                 ├── núcleo de CRM ........ construir  ×  integrar Twenty      ← ADR
                 ├── inbox WhatsApp/IG .... construir  ×  integrar Chatwoot    ← ADR
                 └── automações ........... ver n8n (a licença limita o embutir)
```

- **Twenty × Chatwoot:** complementares. Chatwoot é a conversa (canais, atendentes); Twenty é o relacionamento comercial (empresa, oportunidade, etapa). Ambos têm contatos, então integrar os dois exige decidir qual é a fonte de verdade do contato.
- **Twenty × AsyncHub:** concorrentes. Se o ADR decidir integrar, o AsyncHub vira uma camada (app sob a exceção de aplicação, que pode ser fechado) sobre um Twenty sem modificações; se modificar o Twenty, o AGPL cobra a publicação das mudanças para quem usa pela rede.
- **Twenty × Ever Gauzy:** os dois servem de referência de modelo de dados de pipeline; o Twenty é focado em CRM e mais próximo da stack. Se for para estudar só um, comece pelo Twenty.

## Quando usar

- No ADR do AsyncHub (gatilho 1): rodar local com Docker Compose, criar os objetos que o AsyncHub precisa e medir o que falta (multi-tenant por cliente da Async? integração com cobrança?).
- Como livro-texto: modelo de objetos customizáveis, permissões, workflows e o servidor MCP, antes de desenhar as tabelas do AsyncHub.
- Para a própria Async, só se o processo comercial estiver validado e o AsyncHub não for cobrir isso a tempo; aí a cloud Pro é mais barata em tempo que o self-host.

## Quando não usar

- Hoje, como CRM interno: não há pipeline com volume que um quadro simples não resolva (mesma conclusão da ficha do Ever Gauzy).
- Como "produto" para revender a clientes enquanto o AsyncHub é o produto da casa.
- Com fork modificado oferecido pela rede sem publicar o código.

## Como usar

1. Rodar a skill `decisao-arquitetural` com as opções: (a) construir o CRM no AsyncHub; (b) Twenty self-host sem modificar + app próprio; (c) Twenty só como referência.
2. Teste local: `packages/twenty-docker/docker-compose.yml`, versão fixa (`TAG=v2.63.0`, não `latest`), ≥ 2 GB de RAM.
3. Ligar o MCP só num workspace de teste, com API key de escopo mínimo ou OAuth.

## Riscos e custos

- **Ritmo de versão:** v2.63 com releases frequentes; self-host exige seguir o guia de upgrade e migrações de banco.
- **Licença mista:** conferir se o recurso de que você depende é `@license Enterprise` antes de colocar em produção.
- **Infra:** quatro serviços (server, worker, Postgres, Redis) numa stack que não é o Supabase padrão dos produtos.
- **Dado pessoal:** CRM com e-mail e nome de pessoa física é tratamento sob LGPD; registrar origem e opt-out ([[prospeccao-e-midia-paga]]).

## Ver também

- [[app-asynchub]] · [[chatwoot]] · [[ever-gauzy]] · [[sellbird]] · [[n8n]] · [[ecossistema-de-prospeccao]]
- [[categoria-vendas-e-prospeccao]] · [[catalogo-do-radar]]

## Fontes

- [github.com/twentyhq/twenty](https://github.com/twentyhq/twenty): `LICENSE`, `packages/twenty-docker/docker-compose.yml`, `package.json` do servidor e do front, release v2.63.0, contribuidores via `gh api` (lidos em 2026-11-26)
- [twenty.com/pricing](https://twenty.com/pricing) (2026-11-26)
- [docs.twenty.com — MCP Server](https://docs.twenty.com/user-guide/ai/capabilities/mcp.md) e [Docker Compose (self-host)](https://docs.twenty.com/developers/self-host/capabilities/docker-compose.md) (2026-11-26)
- Relatórios "20 ferramentas para software, IA e automação" e "Sellbird e o ecossistema de prospecção com IA" (2026-11-26): dado, não fonte primária
