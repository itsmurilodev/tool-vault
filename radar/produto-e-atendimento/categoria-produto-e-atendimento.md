---
titulo: "Categoria — Produto & Atendimento"
resumo: "Página-guia de ferramentas open source que tocam os produtos da Async: Chatwoot (inbox omnichannel, decisão de construir ou integrar no AsyncHub) Cal.diy (referência de código para o Encaixe) e Ever Gauzy (referência de modelo de dados comercial para o AsyncHub). Documenso (assinatura) e Global Law (legislação no tempo) entram em avaliar."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, categoria, produto]
status: ativo
atualizado: 2026-11-26
---

# Produto & Atendimento

> **Em uma frase:** projetos open source que fazem parte do que você está construindo. A pergunta não é "uso?", é **"construo, integro ou só estudo?"**.

## 🧠 A ideia em linguagem simples

Dois projetos da lista resolvem o mesmo problema que dois produtos seus:

- O **Chatwoot** já é um inbox de WhatsApp, Instagram e e-mail com atribuição de atendente, que é o núcleo previsto no **AsyncHub**.
- O **Cal.diy** já é um sistema de agendamento (disponibilidade, fuso, conflito de agenda), o mesmo terreno do **Encaixe**.

Isso não quer dizer abandonar os produtos. Quer dizer **não reinventar** o que já foi resolvido, e decidir conscientemente o que é diferencial seu.

> 💡 **Analogia:** antes de construir uma cozinha, visitar uma que já funciona. Você pode copiar a disposição da bancada (referência), comprar o fogão pronto (integrar) ou fazer tudo sob medida (construir), mas decide depois de ver.

## 🧭 Construir, integrar ou estudar

```mermaid
flowchart TD
    Q1{"Essa parte é o diferencial<br/>do seu produto?"} -- "sim" --> B["Construir<br/>(projeto open source vira referência)"]
    Q1 -- "não" --> Q2{"Licença permite?<br/>Stack é sustentável para você?"}
    Q2 -- "sim" --> I["Integrar<br/>(registrar ADR)"]
    Q2 -- "não" --> E["Estudar o modelo de dados<br/>e construir o mínimo"]
```

## 📋 Itens da categoria

| Item | Radar | Quando usar | Ficha |
| --- | --- | --- | --- |
| Chatwoot | ⏳ avaliar | Antes de começar o inbox do AsyncHub: entra no ADR | [[chatwoot]] |
| Cal.diy | ✅ adotar, como referência | Ao implementar ou depurar horários e fuso no Encaixe | [[cal-diy]] |
| Ever Gauzy | ⏳ avaliar, como referência | Ao especificar pipeline, propostas e faturamento do AsyncHub | [[ever-gauzy]] |
| NFS-e pelo Emissor Nacional | ⏳ avaliar | Demanda medida de NFS-e entre clientes de serviço do BizManager; provedor ou certificado da Async + procuração do cliente, sem PFX de cliente no servidor; Jurídico antes de dado real | [[nfse-emissor-nacional]] |
| Calculadora RTC da Receita (CBS/IBS/IS e DANFSe) | ⏳ avaliar | Quando o BizManager ou a Async emitir NFS-e e precisar do grupo IBS/CBS ou do PDF oficial; não para 'imposto estimado' | [[calculadora-rtc-receita]] |
| Documenso | ⏳ avaliar | Volume recorrente de propostas e contratos, com aceite do Jurídico; não para ICP-Brasil | [[documenso]] |
| Global Law | ⏳ avaliar | Redação vigente na data do fato, se o cliente jurídico (ERP Dias do Canto) pedir | [[global-law]] |

## 🔗 Relacionados

- [[app-asynchub]] · [[app-encaixe]] · [[open-source-self-hosted-triagem]]
- Skill [decisao-arquitetural](../../agentes/skills/decisao-arquitetural/SKILL.md)
- Voltar ao [[catalogo-do-radar]] · [[como-usar-o-radar]]
