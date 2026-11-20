---
titulo: "Ever Gauzy — ERP, CRM, RH e gestão de projetos open source (AGPL)"
resumo: "Plataforma de gestão empresarial completa (CRM, pipeline, propostas, faturamento, horas, RH) em Angular + NestJS, AGPL-3.0 com licença comercial à parte e infra pesada. Não é 'o CRM do monday grátis' nem base para o AsyncHub; avaliar só como referência de modelo de dados de pipeline, propostas e faturamento."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, crm, erp, open-source, asynchub]
status: ativo
atualizado: 2026-11-19
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Ao especificar o pipeline comercial, propostas, orçamento ou faturamento do AsyncHub: estudar como o Gauzy modela essas entidades antes de desenhar as tabelas."
quando_nao_usar: "Como base de código do AsyncHub (stack Angular/NestJS diferente da sua, AGPL obriga abrir o código se modificar e vender como serviço); como CRM interno da Async enquanto um quadro simples resolve; como substituto do monday para uma equipe pequena."
pre_requisito: "Requisitos do módulo do AsyncHub levantados (skill levantamento-requisitos); para rodar localmente, Docker Compose 2.20+."
---

# Ever Gauzy

> **Radar: ⏳ avaliar, como referência.** É um sistema de gestão empresarial inteiro, não um CRM leve. Para você, vale como livro-texto de modelo de dados quando o AsyncHub chegar em pipeline, propostas e faturamento, do mesmo jeito que o [[cal-diy]] serve ao Encaixe.

## O que é

- Repositório [`ever-co/ever-gauzy`](https://github.com/ever-co/ever-gauzy), da **Ever Co. LTD**. Site gauzy.co, demo em demo.gauzy.co.
- Números de 2026-11-19 (API do GitHub): criado em 2019-06-02, ~8,9 mil estrelas, ~1,3 mil forks, 139 issues abertas, release `v111.257.2` no mesmo dia. Dois mantenedores da empresa somam ~22 mil commits: **projeto maduro, mantido por empresa**.
- Módulos: CRM (contatos, clientes, leads), **pipeline de vendas**, **propostas**, orçamento, faturamento, pagamentos, receitas e despesas, projetos e tarefas, controle de horas e atividade, RH, recrutamento (ATS), OKR, estoque, base de conhecimento, multiempresa, API headless (REST e GraphQL).
- Stack: TypeScript, **NestJS** no backend, **Angular** no front (ngx-admin), TypeORM/MikroORM, Nx. Produção recomendada: PostgreSQL + Kubernetes. O Docker Compose de produção sobe ainda OpenSearch, Redis, MinIO, Cube, Jitsu e Zipkin.
- **Licença:** a edição Community é **AGPL-3.0**. Há licenças comerciais pagas: Small Business (faturamento anual até US$ 1 milhão) e Enterprise. [INCERTO] Preços não conferidos.

## O que o reel disse vs o que é fato

| Reel (@pedrohtmallet) | Verificado na fonte |
| --- | --- |
| "Alternativa gratuita ao CRM da monday.com" | Parcial. O código é grátis sob AGPL, mas é um ERP com CRM dentro, de outra categoria de complexidade. O monday CRM é SaaS pronto, sem servidor para manter |
| "#1 Repository of the Day" | Selos do GitHub Trending e do Trendshift aparecem no README. Não muda a análise |

O README também abre com propaganda do **Ever Works**, outro produto da mesma empresa ("runtime agêntico que toca negócios inteiros"). Não foi analisado.

## Quando usar

- Ao desenhar o módulo comercial do [[app-asynchub]]: clone o repositório e leia as entidades de lead, pipeline, estágio, proposta, orçamento e fatura antes de criar as tabelas no Supabase. Ajuda a não esquecer caso de borda (multimoeda, proposta que vira projeto, fatura parcial).
- Se um **cliente** da Async pedir um ERP/CRM self-hosted pronto e aceitar operar Postgres e Docker: o Gauzy entra como opção num ADR, ao lado de SaaS.

## Quando não usar

- Como **base do AsyncHub**: a stack (Angular + NestJS) não é a sua (Next.js + Supabase), e a AGPL obriga publicar o código modificado se você vender como serviço. Licença comercial resolve, mas custa.
- Como CRM interno da Async hoje: ninguém precisa de RH, estoque e OKR para gerir uma carteira pequena. Manter Postgres, OpenSearch e Redis custa mais tempo que o problema.
- Lado a lado com o AsyncHub: os dois resolvem a mesma coisa; escolha um.

## Como usar

1. `git clone --depth 1` e procure as entidades do módulo que está especificando em `packages/core` (ou rode a demo com `docker-compose -f docker-compose.demo.yml up` e navegue pelas telas).
2. Anote o que vale copiar como **ideia** (campos, estados, regras). Não copie código para o AsyncHub sem decidir a questão da AGPL.
3. Se um cliente pedir ERP pronto, abra um ADR com a skill [decisao-arquitetural](../../../agentes/skills/decisao-arquitetural/SKILL.md).

## Riscos e custos

- **AGPL:** copiar código para um produto fechado oferecido por rede contamina o produto.
- **Operação:** muitas peças de infraestrutura; o próprio README recomenda Kubernetes em produção.
- **Credenciais de demo:** o Compose de demonstração vem com senhas padrão públicas; nunca exponha essa configuração na internet.

## Ver também

- [[app-asynchub]] · [[chatwoot]] · [[cal-diy]] · [[openproject]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- Reel de @pedrohtmallet (instagram.com/reel/De0Ko_KxRCb), lido em 2026-11-19. O repositório aparece na tela do vídeo.
- [README](https://github.com/ever-co/ever-gauzy), `LICENSES.md` e API do GitHub (estrelas, contribuidores, releases), lidos em 2026-11-19.
