---
titulo: "Categoria — Vendas & Prospecção"
resumo: "Página-guia das ferramentas de prospecção comercial e CRM: Sellbird (descoberta e qualificação de empresas) e Twenty (CRM) só depois de existir ICP escrito e oferta validada; e-mail, verificação e agendamento ficam na nota do ecossistema. LGPD e termos das plataformas vêm antes da ferramenta."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/vendas-e-prospeccao, categoria, vendas]
status: ativo
atualizado: 2026-11-26
---

# Vendas & Prospecção

> **Em uma frase:** ferramenta de vendas multiplica um processo comercial que já funciona. Sem ICP escrito, oferta validada e pesquisa manual virando gargalo, ela só multiplica zero.

## 🧠 A ideia em linguagem simples

As pesquisas de 2026-11-26 sugerem montar de uma vez **Sellbird + Twenty + n8n + verificadores de e-mail**. O vault já tem a regra contrária em [[prospeccao-e-midia-paga]]: primeiro o processo, depois a ferramenta.

- O **Sellbird** acha e qualifica empresas, mas também envia mensagens. Aqui ele entra só como **gerador de lista**, sem envio, e não tem regra de opt-out em português nem menção à LGPD.
- O **Twenty** é um CRM que concorre com o **AsyncHub**, o CRM da própria Async. Entra como opção no ADR de construir ou integrar, como o Chatwoot no inbox.
- Verificação de e-mail, aquecimento de caixa e agendamento só fazem sentido depois de decidir fazer outbound.

> 💡 **Analogia:** comprar a esteira de embalagem antes de ter o que embalar.

## 🧭 Como decidir

```mermaid
flowchart TD
    Q0{"ICP escrito e oferta<br/>validada com clientes reais?"} -- "não" --> W["Esperar: fazer à mão primeiro"]
    Q0 -- "sim" --> Q1{"A pesquisa manual de empresas<br/>virou o gargalo medido?"}
    Q1 -- "não" --> W
    Q1 -- "sim" --> S["Testar Sellbird só como lista,<br/>sem envio automático"]
    S --> Q2{"Contato com pessoa física<br/>ou e-mail nominal?"}
    Q2 -- "sim" --> L["Base legal LGPD, opt-out<br/>e registro de finalidade antes"]
```

## 📋 Itens da categoria

| Item | Radar | Quando usar | Ficha |
| --- | --- | --- | --- |
| Sellbird | ⏳ avaliar | ICP escrito + oferta validada + pesquisa manual como gargalo; testar só como lista, sem envio | [[sellbird]] |
| Twenty | ⏳ avaliar | Opção no ADR construir × integrar do CRM do AsyncHub; referência de modelo de dados | [[twenty-crm]] |

Verificadores de e-mail (Reoon, ZeroBounce, Hunter), aquecimento (TrulyInbox), agendamento (Cal.com × Calendly) e dados geográficos (OpenStreetMap): ver [[ecossistema-de-prospeccao]]. Automação entre serviços: [[n8n]] (infraestrutura; licença SUL, não OSI). Busca e SERP para agentes (DataForSEO, Serper, TinyFish): [[acesso-web-para-agentes]].

## 🔗 Relacionados

- [[prospeccao-e-midia-paga]] · [[app-asynchub]] · [[chatwoot]] · [[openseo]]
- Voltar ao [[catalogo-do-radar]] · [[como-usar-o-radar]]
