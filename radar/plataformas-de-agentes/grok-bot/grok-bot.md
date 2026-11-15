---
titulo: "Grok Bot — bots persistentes com memória, rotinas e chat em grupo (xAI/Cursor)"
resumo: "Bots da xAI com nome, memória, rotinas e chat em grupo, que delegam código aos Cloud Agents da Cursor e rodam com o Mac desligado. Já usado pelo Murilo para ajustes de código. Todos os bots dividem o mesmo computador, logins e apps. Avaliar: concorre com o OpenMausBot, que é o teste atual."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, grok, bots]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Ajuste de código delegado pelo chat que precisa rodar com o Mac desligado (vai para os Cloud Agents da Cursor), se o OpenMausBot não servir; bots sem login sensível no computador compartilhado."
quando_nao_usar: "Ao lado do OpenMausBot (concorrentes); trabalho que depende de arquivo local (mídia do 05-Editor no SSD); app de cliente ou login sensível conectado, porque apps e logins valem para todos os bots."
pre_requisito: "Plano pago da Cursor, link SuperGrok ou seat de Grok Business; Cloud Agents liberados; computador compartilhado sem logins sensíveis."
---

# Grok Bot

> **Radar: ⏳ avaliar.** Funciona para código (você já usou), porque passa a tarefa aos Cloud Agents da Cursor. Mas faz o mesmo papel do [[openmausbot]], que roda o seu Claude Code nos seus arquivos. Fica como plano B, para tarefa que precisa rodar com o Mac desligado.

## O que é

Produto da xAI distribuído com a Cursor. O link `cursor.com/docs/grok-bot` redireciona para `docs.x.ai/grok-bot`. São bots com nome, função, memória e rotinas, que conversam em chat em grupo.

- **Código:** "Grok Bot can delegate coding tasks to separate computers under your existing Cloud Agent controls". Os Cloud Agents vêm ligados por padrão no time. Rotinas podem disparar de evento do GitHub, Linear, Sentry ou PagerDuty. [INCERTO] A doc lida não diz como o bot escolhe o repositório nem se abre PR sozinho.
- **Acesso:** incluído em todo plano pago da Cursor, por link SuperGrok ou em seat do Grok Business. Preço não conferido (a doc aponta para `grok.com/help/grok-bot/plans`).
- **Rotinas:** até 50 por bot, com intervalo mínimo de 5 minutos, gastando o limite semanal de uso. Não existe teto de gasto separado para o Grok Bot.
- **Chat em grupo:** 2 a 6 bots passam trabalho entre si, e **não há como desligar** essa troca. Pedidos de aprovação e rascunhos não aparecem no grupo.
- **Memória:** por bot, sem tela de memória; você gerencia pedindo no chat.

## O fato que pesa

"Every Bot on your account uses the same computer": cookies, sessões, arquivos e credenciais de linha de comando são compartilhados. Cada bot só tem a própria tela, e a doc diz que as telas "não são fronteira de segurança". Apps conectados valem para **todos** os bots. Logins entram por Vault, 1Password ou formulário seguro, e o bot começa sem acesso.

## Quando usar

- Ajuste de código pedido do celular, para rodar com o Mac desligado, se o [[openmausbot]] não resolver.
- Bots que só fazem código e pesquisa, sem login sensível no computador compartilhado.

## Quando não usar

- Junto com o OpenMausBot: escolha uma camada de bots.
- Trabalho que depende de arquivo local, como a mídia do 05-Editor, que fica no SSD e fora do git.
- Com e-mail, WhatsApp ou Slack de cliente conectado: qualquer bot da conta alcança.

## Como usar bem (se ficar com ele)

1. Um bot "Dev" só para código, sem apps conectados além do GitHub.
2. Toda tarefa com cenário de verificação ([[prompt-com-cenarios-de-verificacao]]) e resultado como PR. Você revisa e faz o merge.
3. Não use chat em grupo para código: os bots passam trabalho entre si sem você ver aprovações.
4. Acompanhe o limite semanal de uso, já que não existe teto separado.

## Alternativa

[[openmausbot]]: mesmo formato, roda os seus CLIs (Claude Code, Codex, Grok, Cursor) com computador por bot e nível de aprovação.

## Ver também

- [[orquestradores-de-agentes]] · [[openmausbot]] · [[bots-donos-de-feature]] · [[cursor-cloud-agents]] · [[categoria-plataformas-de-agentes]]

## Fontes

- [xAI Docs — Grok Bot](https://docs.x.ai/grok-bot/overview): páginas de bots, computador e apps, rotinas, chat e times. Lidas em 2026-11-15.
- [xAI — Introducing Grok Bot](https://x.ai/news/introducing-grok-bot).
- Uso relatado pelo Murilo em 2026-11-15: ajustes de código feitos com o Grok Bot.
