---
titulo: "Padrão de pedido por tipo de tarefa (proposta para testar)"
resumo: "Proposta de um modelo de pedido único (objetivo, contexto, entregável e formato, pronto quando, autochecagem, fora do escopo) com o preenchimento típico de 7 tipos de tarefa, para o Murilo aprovar e testar com agentes."
tipo: conceito
dominio: conhecimento
tags: [ia/agentes, prompt, padrao, verificacao]
status: rascunho
atualizado: 2026-12-01
---

# Padrão de pedido por tipo de tarefa

## 📌 Resumo

Esta é uma **proposta** de um jeito único de pedir trabalho a qualquer agente. A ideia é que cada tipo de tarefa tenha o seu preenchimento padrão, testado e melhorado com o uso. O esqueleto é o mesmo do cartão de confirmação dos líderes no Orquestra (objetivo, pronto quando, autochecagem, fora do escopo, suposição). Assim, o que o Murilo pede e o que o agente confirma usam os mesmos campos.

> 💡 **Analogia:** é a ordem de serviço de uma oficina. O formulário é sempre o mesmo, mas "troca de óleo" e "revisão de freio" têm campos preenchidos de jeitos diferentes, e o mecânico sabe o que conferir antes de devolver o carro.

## 🧠 1. O modelo (seis campos)

```text
Objetivo: <o que e para quê, em uma frase>
Contexto: <ponteiros com motivo: arquivo, nota, link; não cole tudo>
Entregável e formato: <o quê, onde, em qual formato de [[formatos-de-entrega]]>
Pronto quando: <1 a 3 critérios observáveis>
Autochecagem: <como cada critério será provado: execução, app, página, fonte; revisor só se o erro custa caro>
Fora do escopo: <o que não fazer e quais ações pedem aprovação: enviar, publicar, apagar, pagar>
```

O "Pronto quando" é o mesmo que volta no fim como tabela **critério → evidência → ✓ / ✗ / não verificado**. Base: [[prompt-com-cenarios-de-verificacao]] e o §7 de [[engenharia-de-contexto-e-avaliacao-de-agentes]].

## 🧠 2. Preenchimento por tipo de tarefa

| Tipo | Entregável e formato | Pronto quando (típico) | Autochecagem | Fora do escopo |
| --- | --- | --- | --- | --- |
| **Avaliar ferramenta** | Ficha em `radar/<categoria>/<item>/` (modelo `ficha-de-radar`) | Veredito com quando usar e quando não usar; preço e licença com link | Fonte primária lida (repositório, documentação, preço); Revisor se a ficha for nova ou o veredito mudar | Instalar ou configurar |
| **Código ou bug** | Diff + saída dos comandos | Repro falha antes e passa depois; lint, testes e build ok; o fluxo foi usado no app ou no navegador | Execução real (`verify-<app>`, navegador), não só lint e testes; revisor em produção, dinheiro ou login | Publicar, mudar teste para passar, refatorar fora do escopo |
| **Prompt para outra IA** | Prompt com tags ([[modelo-de-prompt-em-10-blocos]] e a skill `prompt-engineering-agente`) | Rodado em 3 a 5 casos de teste com resultado esperado | Rodar os casos e comparar; a nota do próprio modelo não conta como prova | Enviar a terceiros |
| **Conteúdo (roteiro, post)** | Roteiro por slide ou texto no formato da rede | Tempo total dentro da faixa; cada afirmação tem prova real ou fonte | Ler em voz alta e cronometrar; conferir comandos e números citados | Publicar ou agendar |
| **Rotina ou relatório** | Resumo de rotina (Envios, Respostas, Erros, Pendências, Próximo marco, Não conferido) | Todas as seções presentes; números batem com a fonte | Conferir 1 ou 2 números na origem | Agir sobre o que o relatório encontrou |
| **Mensagem a terceiro** | Rascunho + lista de destinatários ([[mensagem-a-leads-e-ofertas]]) | Estrutura completa; dor conferida no dia; preço da tabela vigente | Abrir o site ou perfil citado e conferir a dor; conferir a validade da oferta | Enviar sem aprovação do Murilo |
| **Guia técnico para iniciante** | Guia passo a passo (passos curtos, o que não mexer, prints no fim) | Um passo por ação; os comandos rodaram de verdade | Executar o guia numa máquina limpa ou VM | Mexer na máquina do Murilo |

## 🧠 3. Como testar a proposta

1. Escolher 2 tipos com tarefa real nesta semana (sugestão: "código ou bug" no CRM do Docanto e "mensagem a terceiro").
2. Pedir com o modelo preenchido e registrar: o agente entendeu de primeira? A autochecagem pegou algum erro? O Murilo achou algo que a autochecagem não pegou?
3. Depois de 3 a 5 pedidos por tipo, ajustar a linha da tabela e marcar o tipo como **validado**.
4. Só então, com pedido do Murilo, virar skill ou regra nos líderes.

Medida de sucesso: **custo por tarefa aprovada** e quantas entregas voltaram com erro que a autochecagem deveria ter pegado ([[validacao-de-orquestrador-de-agentes]]).

## ⚠️ Erros comuns

- Escrever "Pronto quando" como opinião ("ficar bom"), que não dá para provar.
- Aceitar lint e testes verdes como prova de que funciona. Em 30/11/2026, a Inbox do CRM do Docanto quebrou em produção com lint 0/0 e 98/98 testes passando.
- Aplicar o modelo cheio em pergunta rápida: o padrão é para pedido com entregável.

## 🔗 Ver também

- [[formatos-de-entrega]] · [[mensagem-a-leads-e-ofertas]] · [[modelo-de-prompt-em-10-blocos]] · [[prompt-com-cenarios-de-verificacao]]
- [[engenharia-de-contexto-e-avaliacao-de-agentes]] · [[validacao-de-orquestrador-de-agentes]]
- Skill [prompt-engineering-agente](../../agentes/skills/prompt-engineering-agente/SKILL.md)

## 📚 Fontes

- Pedido e material do Murilo, via Assistente do WhatsApp, em 2026-12-01.
- Regra de confirmação e autochecagem adotada no Orquestra em 2026-11-30 (`/Users/murilo/Projetos/orquestra/docs/ajustes-internos/2026-11-30-confirmacao-do-entendimento-e-autoavaliacao.md`).
- Pesquisa do Me. Cofre de 2026-11-30 sobre autoavaliação de agentes.
