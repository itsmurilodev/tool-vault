---
titulo: "Inbox Zero — assistente de IA para Gmail e Outlook (triagem, regras, rascunhos)"
resumo: "Organiza a caixa, rascunha respostas, bloqueia cold email e descadastra em lote, com nuvem paga (a partir de US$ 20/usuário/mês no anual) ou self-host. Licença AGPL com termos extras que restringem monetizar e exigem licença Enterprise a partir de 5 usuários. Sem dor de e-mail medida: avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, email, ia, open-source]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "Gatilho: e-mail relevante se perdendo ou triagem tomando tempo medido (ex.: mais de 30 min/dia) que filtros do Gmail e o rascunho por agente com aprovação não resolveram. Teste self-host local numa conta secundária, só com rascunho e etiqueta, nunca envio ou exclusão automáticos."
quando_nao_usar: "Quando filtros do Gmail bastam; para revender ou embutir num produto pago da Async (proibido pelos termos extras sem permissão escrita); a partir de 5 usuários sem licença Enterprise; com envio, exclusão ou encaminhamento autônomos ligados; na caixa principal antes de testar numa secundária."
pre_requisito: "Dor de e-mail medida; conta Gmail ou Outlook secundária para teste; Docker e Node.js 24+; chave de LLM própria; app OAuth próprio no Google Cloud com o menor escopo que funcionar."
---

# Inbox Zero

> **Radar: ⏳ avaliar.** Ferramenta madura e ativa, mas sem dor de e-mail registrada no vault. Dois cuidados que o relatório não deixa claros: a licença não é AGPL "pura" e o app pede acesso amplo à caixa.

## O que é

`elie222/inbox-zero` (site getinboxzero.com), da Inbox Zero Inc. Duas partes independentes: um **assistente de IA** que roda em segundo plano no Gmail ou Outlook (regras em linguagem natural, rascunho no seu tom, *Reply Zero*, descadastro e arquivamento em lote, bloqueio de cold email, briefing antes de reunião, salvar anexos no Drive/OneDrive, conversa por Slack ou Telegram) e um **cliente de e-mail** (web e desktop Electron abertos; iOS fechado). Dados da API do GitHub em 2026-11-26:

- ~13,1 mil estrelas, ~1,7 mil forks, ~100 contribuidores (contagem da API, com anônimos); criado em 2023-07-12; última release `desktop-v0.1.30` em 2026-11-22. O GitHub mostra a licença como `NOASSERTION`.
- **Licença (lida em `LICENSE`):** AGPL-3.0 **com termos adicionais** da Inbox Zero Inc.: (1) proibido usar para fins comerciais que monetizem o próprio software (vender acesso, oferecer como serviço pago, incorporar em produto vendido) sem permissão escrita; (2) organização com **5 ou mais** usuários a negócio precisa de licença Enterprise. Isentos: uso pessoal, educacional, pesquisa e organizações com menos de 5 usuários. Não é open source no sentido da OSI; a compatibilidade desses termos com a própria AGPL é questão jurídica que não cabe aqui.
- Self-host: `npx @inbox-zero/cli setup` e `start`, com **Docker e Node.js v24+** (README).
- Preços (getinboxzero.com/pricing, lido em 2026-11-26), por usuário/mês: **Starter** US$ 25 (US$ 20 no anual), **Plus** US$ 35 (US$ 28), **Professional** US$ 50 (US$ 40), Enterprise sob consulta (inclui *on-premise*). Cada plano inclui 2 contas de e-mail por usuário; 7 dias de teste.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| "AGPL, self-host gratuito em licença" | **Incompleto:** AGPL + restrição de monetização + licença Enterprise a partir de 5 usuários |
| Node.js 24+ para a CLI | Confere (README) |
| Docker, CLI administrativa, OAuth | Confere |
| "Preços atuais completos não confirmados" | Agora confirmados: US$ 25/35/50 por usuário/mês (20/28/40 no anual) |
| Tratar e-mail recebido como não confiável (prompt injection) | Correto e importante: o assistente lê e-mail de terceiros e age sobre a caixa |

## Quando usar

- Caixa da Async com volume que já atrapalha (medido), depois de tentar filtros do Gmail.
- Uso pessoal ou da Async enquanto ela tiver **menos de 5** usuários a negócio.

## Quando não usar

- Para resolver o que um filtro resolve.
- Para oferecer gestão de e-mail com IA a clientes da Async: os termos extras proíbem sem permissão escrita.
- Somado a outro triador: os [[orquestradores-de-agentes]] já preveem bot que faz triagem e rascunho do Gmail com você enviando. Escolha um caminho.
- Não confundir com o [[mailflare]], que é o servidor de e-mail no domínio, não um assistente sobre o Gmail.

## Como usar (se o gatilho aparecer)

1. Conta Gmail secundária, self-host local com a CLI, app OAuth próprio.
2. Ligar só etiqueta e rascunho; deixar envio, exclusão e encaminhamento desligados.
3. Medir por duas semanas o tempo de triagem antes e depois; se não cair, remover.

## Riscos e custos

- **Escopo OAuth amplo** sobre a caixa inteira; quem tem o servidor tem a caixa. No self-host, a responsabilidade é sua (LGPD, backup, segredo do OAuth).
- **Prompt injection:** e-mail recebido pode tentar mandar o assistente agir; mantenha ações de escrita com aprovação humana.
- **Custo de LLM** à parte no self-host.
- **Licença com termos extras**: revisar com o Jurídico Async antes de qualquer uso comercial.

## Ver também

- [[mailflare]] · [[orquestradores-de-agentes]] · [[email-transacional]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/elie222/inbox-zero](https://github.com/elie222/inbox-zero): README, `LICENSE` (termos adicionais), API do GitHub, lidos em 2026-11-26
- [getinboxzero.com/pricing](https://www.getinboxzero.com/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Inbox Zero
