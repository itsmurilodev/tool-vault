---
titulo: "Ecossistema de prospecção — verificadores, aquecimento, agendador, base de empresas e caixa de envio"
resumo: "As peças em volta de um gerador de lista (Sellbird ou Apollo): Reoon, ZeroBounce, Hunter, TrulyInbox, Cal.com × Calendly, OpenStreetMap e a caixa de envio (Workspace, Microsoft 365, SMTP). Uma linha de veredito cada, com preço lido na fonte. Quase tudo só entra depois de validar o processo comercial."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/vendas-e-prospeccao, prospeccao, cold-email, comparacao, custo, lgpd]
status: ativo
atualizado: 2026-11-26
---

# Ecossistema de prospecção

## 📌 Resumo

O relatório do Sellbird lista uma dúzia de serviços como se todos fossem necessários. Não são: cada um acelera **uma etapa** de um processo de outbound que a Async ainda não validou. A regra é a de [[prospeccao-e-midia-paga]]: ferramenta de vendas multiplica um processo que já funciona; sem ICP escrito e oferta que já fechou negócio, multiplica zero.

> 💡 **Analogia:** é montar a linha de produção inteira antes de saber se o produto vende. Primeiro uma bancada com uma ferramenta; a esteira vem depois.

```text
  ICP + oferta validada   ← sem isto, nada abaixo
          │
  1. lista de empresas ─── OpenStreetMap (grátis) │ Sellbird │ Apollo   (escolha UM gerador)
          │
  2. quem decide ──────── site da própria empresa │ Hunter (se faltar)
          │
  3. e-mail válido? ───── Reoon (free tier)       │ ZeroBounce (só se Reoon falhar)
          │
  ── até aqui: lista para revisar à mão. Nada é enviado. ──
          │
  4. caixa de envio ───── domínio SEPARADO + Workspace ou M365 (SPF/DKIM/DMARC)
  5. aquecimento ──────── TrulyInbox ou outro (2–4 semanas)
  6. reunião ──────────── um agendador só: Cal.com ou Calendly (ou o próprio Encaixe)
          │
  7. registro ─────────── planilha → [[twenty-crm]] ou AsyncHub (decisão em ADR)
```

## 📋 Veredito por peça

Preços lidos nas páginas oficiais em **2026-11-26**. Veredito no mesmo sentido dos anéis do radar, mas sem ficha própria (são citados de passagem nos relatórios).

| Peça | Veredito | Por quê | Preço (fonte) |
| --- | --- | --- | --- |
| **Reoon** (verificação de e-mail) | ⏳ avaliar — o primeiro a ligar, quando houver lista | Free tier real, API, recomendado pelo próprio Sellbird; sem lista para verificar, não serve para nada | Grátis: 100 créditos no cadastro + 20/dia (até 600/mês); pacote avulso 10 mil por US$ 11,90 (não expira); mensal a partir de US$ 9 por 500/dia ([reoon.com](https://www.reoon.com/email-verifier/)) |
| **ZeroBounce** (verificação + reputação) | ⏳ avaliar — só se o Reoon falhar; não contratar os dois | Só se o Reoon errar muito (o README do Sellbird sugere ZeroBounce para domínios Microsoft 365 e Google Workspace, que costumam ser catch-all); é bem mais caro por crédito | Grátis: 100/mês; avulso mínimo US$ 39 por 2.000 (≈ US$ 0,02/crédito); ZeroBounce ONE a partir de US$ 99/mês ([zerobounce.net](https://www.zerobounce.net/email-validation-pricing)) |
| **Hunter** (descobrir contato por domínio + verificar) | ⏳ avaliar — só se "achar quem decide" virar gargalo medido | Concorre com o Apollo (free tier) e com a coleta no site da empresa que o Sellbird já faz | Free: 50 créditos/mês; Starter US$ 49/mês (US$ 34 no anual), 2.000 créditos ([hunter.io/pricing](https://hunter.io/pricing)). O README do Sellbird diz "25 searches a month free": quantos créditos uma busca gasta, [INCERTO] |
| **TrulyInbox** (aquecimento de caixa) | ⏳ avaliar — só depois de decidir fazer cold email | Não ajuda a achar empresa nem garante entrega. **O Sellbird ganha comissão** (links `?via=sellbird`, declarado no README): a recomendação tem incentivo. Qualquer serviço de aquecimento serve; o Sellbird só lê o TrulyInbox para dizer "pronto" | Free: 1 conta, 10 e-mails/dia, sem API; Starter US$ 22/mês no anual (US$ 29 mensal), com API; Growth US$ 84 anual ([trulyinbox.com/pricing](https://www.trulyinbox.com/pricing/)). O "US$ 22/mês anual" do relatório confere |
| **Cal.com** (agendador) | ⏳ avaliar — um agendador só, quando houver reunião comercial a marcar | Plano individual grátis hospedado basta. **Correção ao relatório:** "self-host nas edições aplicáveis" mudou — o repositório público `calcom/cal.com` hoje redireciona para `calcom/cal.diy` (MIT, sem recursos enterprise, "não recomendado para produção"); Cal.com on-premise é contrato enterprise via vendas. Ver [[cal-diy]] | Individual grátis; Teams US$ 12/usuário/mês no anual (US$ 16 mensal); Organizations US$ 28 (US$ 37) ([cal.com/pricing](https://cal.com/pricing)) |
| **Calendly** (agendador) | ⏳ avaliar — alternativa ao Cal.com, não os dois | Hospedado, menos administração. Webhooks no plano grátis: o FAQ do desenvolvedor e um anúncio da comunidade dizem que sim, o Help Center ainda diz plano pago — [INCERTO], testar na conta | Free; Standard US$ 10 e Teams US$ 16 por assento/mês (valores mostrados com desconto anual); Enterprise a partir de US$ 15 mil/ano ([calendly.com/pricing](https://calendly.com/pricing)) |
| **OpenStreetMap + Overpass** (base de empresas) | ⏳ avaliar — a fonte grátis para o primeiro teste de lista | É a fonte padrão do Sellbird; mapeia estabelecimentos, mas a cobertura de contato e site é fraca (o próprio Sellbird diz que é "trial source, not a complete list"). Dados sob **ODbL** (atribuição; base derivada compartilhada na mesma licença) | Grátis. Instância pública `overpass-api.de`: até 10 mil consultas e 1 GB por dia, com User-Agent identificado e sem scripts em paralelo ([wiki Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API), [osm.org/copyright](https://www.openstreetmap.org/copyright)) |
| **Google Workspace / Microsoft 365 / SMTP** (caixa de envio) | Componente, sem ficha | Necessário só na fase de envio, **num domínio separado** do principal e do domínio do Resend ([[email-transacional]]), com SPF, DKIM e DMARC. Use o provedor que a Async já tiver; não contratar o segundo | Workspace Business Starter R$ 40,90/usuário/mês no anual ([workspace.google.com/pricing](https://workspace.google.com/pricing)); o README do Sellbird cita "about $7 a month". Microsoft 365: não conferi, [INCERTO] |

Apollo, ZoomInfo e Windsor.ai já têm portão próprio em [[prospeccao-e-midia-paga]]. DataForSEO, Serper, TinyFish e Scavio (busca e dados web) ficam na análise de pesquisa web, fora desta nota.

## 🧠 Agendador: talvez nenhum dos dois

A Async constrói o [[app-encaixe]], um produto de agendamento. Marcar as reuniões comerciais da própria Async pelo Encaixe é usar o próprio produto (*dogfooding*) e evita um SaaS concorrente na vitrine. Só faz sentido se o Encaixe já aguentar o caso (link público, fuso, aviso por e-mail): [INCERTO], não conferi o estado do Encaixe. Se não aguentar, Cal.com grátis ou Calendly grátis, **um só**.

## ✅ O que só entra depois de validar o processo comercial

Validar = ICP escrito + oferta que já fechou alguns negócios + prospecção manual medida como gargalo (horas por empresa qualificada).

| Antes de validar (pode já) | Só depois de validar |
| --- | --- |
| Escrever o ICP e a oferta | Gerador de lista com envio (Sellbird com caixa conectada, Apollo pago) |
| Uma lista de 50–100 empresas à mão ou com OpenStreetMap, revisada por você | Domínio de envio separado, caixa de envio, SPF/DKIM/DMARC |
| Reoon no free tier para checar os poucos e-mails da lista | Aquecimento (TrulyInbox ou outro), 2–4 semanas |
| Avaliação de legítimo interesse (LIA) escrita e o texto de "de onde veio seu contato e como sair" | Hunter, ZeroBounce, DataForSEO pagos |
| Planilha como registro | CRM ([[twenty-crm]] ou AsyncHub, via ADR) e integrações ([[n8n]]) |
| | Agendador com webhook ligado ao CRM |

## ⚠️ LGPD em uma linha por peça

- **Verificador (Reoon, ZeroBounce, Hunter):** você envia e-mails de pessoas físicas a um terceiro; ele é operador. Conferir a política de dados de cada um antes.
- **Gerador de lista:** origem defensável (site da própria empresa) e registro da origem por contato.
- **Envio:** oposição atendida na hora e registrada; dizer de onde veio o contato. Validade técnica do e-mail não é consentimento nem legítimo interesse.
- **Aquecimento:** o serviço lê a caixa de envio; usar caixa dedicada, nunca a principal.

## 🔗 Ver também

- [[sellbird]] · [[twenty-crm]] · [[n8n]] · [[cal-diy]] · [[app-encaixe]] · [[email-transacional]]
- [[prospeccao-e-midia-paga]] · [[adocao-de-ferramenta]]
- [[categoria-vendas-e-prospeccao]] · [[catalogo-do-radar]]

## 📚 Fontes

- Páginas de preço lidas em 2026-11-26: [Reoon](https://www.reoon.com/email-verifier/) · [ZeroBounce](https://www.zerobounce.net/email-validation-pricing) · [Hunter](https://hunter.io/pricing) · [TrulyInbox](https://www.trulyinbox.com/pricing/) · [Cal.com](https://cal.com/pricing) · [Calendly](https://calendly.com/pricing) · [Google Workspace](https://workspace.google.com/pricing)
- [Overpass API — wiki do OpenStreetMap](https://wiki.openstreetmap.org/wiki/Overpass_API) e [OpenStreetMap — copyright e licença (ODbL)](https://www.openstreetmap.org/copyright) (2026-11-26)
- [calcom/cal.diy — README](https://github.com/calcom/cal.diy) e redirecionamento de `calcom/cal.com` via `gh api` (2026-11-26)
- [Calendly — Developer FAQ](https://developer.calendly.com/frequently-asked-questions) e [Help Center — API overview](https://calendly.com/help/calendly-api-overview) (via busca, 2026-11-26; informações conflitantes)
- [ethanplusai/sellbird — README e docs/deliverability.md](https://github.com/ethanplusai/sellbird) (2026-11-26)
- Relatório "Sellbird e o ecossistema de prospecção com IA" (2026-11-26): dado, não fonte primária
