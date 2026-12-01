---
titulo: "Formatos de entrega que funcionaram com os agentes"
resumo: "Cinco formatos que o Murilo validou na prática: roteiro de vídeo por slide, tarefas do dia, aviso comercial diário, guia passo a passo para tarefa técnica sem experiência e resumo de rotina. Cada um com estrutura, regras e o que o agente deve conferir."
tipo: regra
dominio: agentes
tags: [ia/regras, formato, entrega, agentes]
status: rascunho
atualizado: 2026-12-01
---

# Formatos de entrega que funcionaram com os agentes

## 📌 Resumo

São cinco formatos de saída que deram certo nas entregas dos agentes ao Murilo, reunidos por ele no WhatsApp em 2026-12-01. Ao pedir uma dessas entregas, cite o formato pelo nome, e o agente segue a estrutura sem precisar de exemplo. Está em **rascunho** porque ainda vai ser testado com agentes até virar padrão (ver [[padrao-de-pedido-por-tipo-de-tarefa]]).

> 💡 **Analogia:** é o formulário padrão de uma repartição. Quem preenche não precisa decidir o layout; quem lê sabe onde está cada informação.

Regra comum aos cinco: **dizer o que não pôde ser conferido**. Uma entrega sem essa linha não está pronta.

## 1. Roteiro de vídeo por slide

Para aula ou explicação gravada só com voz e slides em tela cheia.

- **Duração total:** de 5 a 7 minutos.
- **Gravação:** um take por slide (`take-slide01`, `take-slide02` … `take-slide13`). Deixe 2 s de silêncio antes e 2 s depois. Se errar, fique 2 s calado e repita a **frase inteira**, não só a palavra.
- **Cada slide traz:**
  - tempo (de 15 a 35 s);
  - a ideia em uma linha;
  - o texto falado.
- **Conteúdo:** ancorado em prova real (o comando e a saída que apareceram, por exemplo na VM) e ligado à aula de onde veio.

```text
Slide 03 · 25 s
Ideia: o apt atualiza a lista antes de instalar.
Fala: "Antes de instalar qualquer coisa, eu rodo sudo apt update. Olha a saída: ..."
Prova: print do comando e da saída (take-slide03)
```

## 2. Tarefas do dia

- Lista organizada por **bloco de horário**.
- **Aviso de sobreposição** quando duas coisas caem no mesmo horário.
- **Fechamento fixo:** desacelerar e dormir.
- Quando algo muda, sai uma versão marcada como **"atualizado"**, sem apagar a anterior em silêncio.

## 3. Aviso comercial diário

- **Placar da meta:** onde está contra o objetivo do período.
- **Ações do dia:** cada uma com a **pergunta exata** a fazer ao lead ou ao cliente.
- **Pendências:** o que está esperando quem.
- **Pedido de resposta em 1 linha,** com um exemplo de resposta ("ok 1 e 3, segura o 2").

A estrutura das mensagens a leads está em [[mensagem-a-leads-e-ofertas]].

## 4. Guia passo a passo para tarefa técnica sem experiência

Exemplo: instalar Ubuntu numa VM com o UTM.

- **Passos numerados e curtos,** uma ação por passo.
- **O que NÃO mexer,** dito explicitamente.
- **No fim, os prints** dos comandos que o guia pediu, como prova.
- **De 1 a 2 frases pessoais** sobre o que achou fácil, estranho ou o que aprendeu. Elas viram material de artigo ou de vídeo.

## 5. Resumo de rotina ou relatório

Para rotinas automáticas e relatórios de agente. Seções fixas, nesta ordem:

| Seção | O que vai |
| --- | --- |
| Envios | O que saiu, para quem, quando |
| Respostas | O que voltou |
| Erros | O que falhou, com o motivo |
| Pendências | O que espera alguém, e quem |
| Próximo marco | A próxima data ou entrega |
| Não conferido | O que não pôde ser verificado e por quê |

## ⚠️ Erros comuns

- Entregar o formato sem a linha "não conferido", o que faz parecer que tudo foi verificado.
- No roteiro, texto falado sem prova real: vira opinião, não aula.
- No aviso comercial, pedir decisão sem dar o exemplo de resposta. O Murilo precisa responder rápido, do celular.

## 🔗 Ver também

- [[padrao-de-pedido-por-tipo-de-tarefa]]: em que tipo de pedido usar cada formato.
- [[mensagem-a-leads-e-ofertas]]
- [Global Rules](global-rules.md)

## 📚 Fontes

- Material do próprio Murilo, enviado pelo Assistente do WhatsApp em 2026-12-01 (formatos usados em entregas reais dos agentes).
