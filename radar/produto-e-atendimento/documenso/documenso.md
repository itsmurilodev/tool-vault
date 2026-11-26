---
titulo: "Documenso — assinatura eletrônica open source (alternativa ao DocuSign)"
resumo: "Envio de documento para assinatura com campos, modelos, API v2 e webhooks. Núcleo AGPL-3.0, com uma pasta ee/ sob licença comercial; nuvem Free com 5 documentos/mês. Sem demanda recorrente de contrato medida na Async: avaliar, e com revisão jurídica antes de usar com cliente."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, open-source, assinatura, contratos, asynchub]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Gatilho: a Async passar a assinar propostas ou contratos com frequência (mais do que o Free de 5 documentos/mês cobre, ou com fluxo manual que já atrasa fechamento), ou o AsyncHub precisar de assinatura integrada à proposta. Teste na nuvem Free com um documento real, depois de o Jurídico aceitar o tipo de assinatura."
quando_nao_usar: "Quando o ato exige assinatura qualificada ICP-Brasil ou o cliente exige um fornecedor específico; para poucos documentos por mês (o Free resolve sem integrar nada); self-host sem certificado de assinatura e backup definidos; usar recurso da pasta ee/ em produção sem assinatura Enterprise."
pre_requisito: "Volume recorrente de documentos; aceite do Jurídico Async sobre assinatura eletrônica simples/avançada para aquele contrato; para self-host, certificado .p12 (ou HSM) e servidor com Postgres."
---

# Documenso

> **Radar: ⏳ avaliar.** Boa base aberta e com API madura, mas a Async não tem volume de contratos registrado que justifique integrar. O ponto que decide não é técnico: é saber se a assinatura eletrônica que ele produz serve para o contrato em questão.

## O que é

`documenso/documenso` (site documenso.com). Envio de documento para assinatura, com destinatários, campos, modelos reutilizáveis, trilha de auditoria e assinatura digital do PDF com certificado. Stack Next.js/Remix + tRPC + Prisma (Postgres). Dados da API do GitHub em 2026-11-26:

- ~15,9 mil estrelas, ~3,5 mil forks, ~193 contribuidores (contagem da API, com anônimos); criado em 2023-03-12; release `v2.22.0` em 2026-11-13.
- **Licença dupla, ler antes de usar:** o repositório é **AGPL-3.0**, mas `packages/ee/` está sob a **Documenso Commercial License**: só pode ir para produção com assinatura Enterprise (desenvolvimento e teste são livres). O arquivo `packages/ee/FEATURES` lista o que fica ali: módulo de cobrança Stripe, portal de autenticação da organização, reautenticação por passkey/2FA, 21 CFR, domínios de e-mail, *embed authoring* (e white label), **CSC signing** e suporte Enterprise.
- **API v2** (`https://app.documenso.com/api/v2`) e **webhooks** (docs.documenso.com/docs/developers/api, lido em 2026-11-26). A doc avisa que "documents" e "templates" estão sendo substituídos por "envelopes".
- Self-host exige um **certificado de assinatura** (`.p12` autoassinado gerado com OpenSSL, ou Google Cloud HSM), conforme `SIGNING.md`.
- Preços (documenso.com/pricing, lido em 2026-11-26): **Free** 5 documentos/mês e até 10 destinatários por documento; **Individual** US$ 25/mês (US$ 300/ano); **Teams** US$ 40/mês (US$ 480/ano), 5 usuários e US$ 8 por usuário extra; **Platform** US$ 250/mês (US$ 3.000/ano); Enterprise sob consulta. Licença self-host paga existe, sem preço na página.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Free: 5 documentos/mês, até 10 destinatários | Confere |
| Individual US$ 25 e Teams US$ 40/mês no anual | Confere (US$ 300 e US$ 480/ano) |
| API REST v2, webhooks, self-hosting | Confere |
| "Community self-host sem custo de licença" | **Parcial:** o núcleo AGPL é livre; os recursos de `packages/ee/` exigem assinatura Enterprise em produção |
| Não presumir equivalência à ICP-Brasil | Correto. O Documenso assina o PDF com o certificado da instância, não com certificado ICP-Brasil do signatário |
| Relatos de problemas com certificado e permissões no Docker | Não conferido [INCERTO]; a doc oficial tem página de *troubleshooting* para self-host |

## Quando usar

- Propostas e contratos de serviço da Async, quando o volume deixar de caber no Free e o Jurídico aceitar assinatura eletrônica sem ICP-Brasil para aquele tipo de contrato.
- Como opção no ADR do [[app-asynchub]] se a proposta comercial precisar de aceite assinado dentro do produto (integrar por API, não copiar código, por causa da AGPL e da pasta `ee/`).

## Quando não usar

- Ato que a lei ou o cliente exige com certificado ICP-Brasil (assinatura qualificada). Para isso, provedor nacional com ICP.
- Poucos documentos: o Free da nuvem resolve sem servidor.
- Self-host contando com recursos da pasta `ee/` (passkey/2FA na assinatura, white label, CSC) sem pagar Enterprise.

## Como usar (se o gatilho aparecer)

1. Levar ao Jurídico Async a pergunta concreta: "este contrato pode ser assinado com assinatura eletrônica simples/avançada?". Não é parecer jurídico.
2. Testar na nuvem Free com um documento real e conferir o certificado de auditoria gerado.
3. Para o AsyncHub, integrar pela API v2 e webhooks; registrar a decisão num ADR com a skill `decisao-arquitetural`. Alternativas do relatório a comparar nessa hora: DocuSeal, OpenSign, Clicksign, ZapSign.

## Riscos e custos

- **Validade jurídica** depende do contrato e da contraparte; é a principal incerteza.
- **Licença:** AGPL no núcleo (modificar e oferecer a terceiros obriga a publicar), comercial na pasta `ee/`.
- **Dado pessoal:** documentos e assinantes ficam na nuvem da Documenso ou no seu servidor (LGPD, retenção).
- **Self-host:** guardar e renovar o certificado de assinatura; perder a chave invalida a cadeia de novos documentos.

## Ver também

- [[app-asynchub]] · [[cal-diy]] · [[chatwoot]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- [github.com/documenso/documenso](https://github.com/documenso/documenso): README, LICENSE, `SIGNING.md`, `packages/ee/LICENSE`, `packages/ee/FEATURES`, API do GitHub, lidos em 2026-11-26
- [docs.documenso.com/docs/developers/api](https://docs.documenso.com/docs/developers/api), lido em 2026-11-26
- [documenso.com/pricing](https://documenso.com/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Documenso
