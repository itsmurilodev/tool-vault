---
titulo: "Postiz — agendador de redes sociais open source com MCP, CLI e API"
resumo: "Agenda e publica em Instagram, TikTok, YouTube e outras redes, com calendário, aprovação, analytics, API, webhooks e MCP; AGPL-3.0 self-host ou nuvem a partir de US$ 29/mês (US$ 23 no anual). Faz o que o Buffer já faz no 05-Editor (e sobrepõe a Metricool): evitar enquanto o Buffer servir."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, redes-sociais, agendamento, open-source, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: marketing-e-conteudo
natureza: plataforma
quando_usar: "Reavaliar se o Buffer deixar de servir ao 05-Editor num ponto medido (limite de canais ou de fila do plano, falta de aprovação em equipe, preço) ou se a Async passar a gerir redes de vários clientes; aí comparar Postiz Cloud com o plano pago do Buffer e trocar, não somar."
quando_nao_usar: "Ao lado do Buffer (dois agendadores) ou como fonte de métricas ao lado da Metricool; self-host antes de ter app aprovado em cada rede (TikTok não auditado só posta privado); como serviço de social media para clientes sem contrato e sem app aprovado."
pre_requisito: "Motivo registrado para sair do Buffer; para self-host, apps de desenvolvedor aprovados no Meta, TikTok e YouTube, Postgres, Redis, armazenamento e Temporal."
---

# Postiz

> **Radar: ⛔ evitar (redundante).** É um bom agendador, e o MCP/CLI é atraente para agentes, mas o 05-Editor já posta pelo Buffer (`scripts/postar_buffer.py`, `guias/postagem.md`) e mede pela [[metricool]]. A regra da categoria é um agendador e um medidor. Alternativa: manter Buffer para postar e Metricool para métricas.

## O que é

`gitroomhq/postiz-app` (site postiz.com). Agendamento e publicação multiplataforma, calendário, biblioteca de mídia, legendas por canal, comentários e aprovação em equipe, analytics, RSS, "Smart Agent" e IA (com chave própria no self-host). Stack Next.js + NestJS + Prisma (Postgres) + **Temporal**, com Resend para notificações. Dados da API do GitHub em 2026-11-26:

- Licença **AGPL-3.0**; criado em 2023-07-08; ~42,5 mil estrelas, ~8,1 mil forks; ~75 contribuidores (contagem da API, com anônimos); release `v2.26.0` em 2026-11-13.
- Há providers para Instagram, TikTok e YouTube no código (`libraries/nestjs-libraries/src/integrations/social/*.provider.ts`).
- **Superfícies para agentes:** API pública, webhooks, MCP (hospedado na nuvem; no self-host, aponta para a sua instância) e CLI `gitroomhq/postiz-agent` (AGPL-3.0 no arquivo de licença; o GitHub mostra `NOASSERTION`). Há nó oficial para n8n.
- O README diz que não restringe recursos por licença: a diferença entre nuvem e self-host é infraestrutura e **aprovação dos apps nas redes** (a nuvem já tem apps aprovados; no self-host você cria os seus e passa pela revisão de Meta, YouTube e TikTok, "que pode levar semanas").
- Preços (postiz.com/pricing, lido em 2026-11-26): **Standard** US$ 29/mês (US$ 23 no anual), 5 canais; **Team** US$ 39 (US$ 31), 10 canais; **Pro** US$ 49 (US$ 39), 30 canais; **Ultimate** US$ 99 (US$ 79), 100 canais. Posts ilimitados, MCP/CLI/API em todos os planos, 7 dias de teste.
- **TikTok** (developers.tiktok.com/doc/content-sharing-guidelines, lido em 2026-11-26): cliente de API não auditado só publica com visibilidade `SELF_ONLY`, até 5 usuários por 24 h, e a conta precisa estar privada.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Standard US$ 29, Team US$ 39, Pro US$ 49, Ultimate US$ 99/mês | Confere (anual: 23/31/39/79) |
| API, CLI, MCP oficial, webhooks, Docker | Confere |
| Self-host comunitário gratuito | Confere (AGPL-3.0) |
| "Recursos recentes podem chegar primeiro ao cloud" | O README diz o contrário ("não restringimos recursos"); a diferença real é a aprovação dos apps |
| TikTok limita apps não auditados a privado | Confere (SELF_ONLY, até 5 usuários/24 h) |
| Alternativas: Buffer, Metricool | O relatório não diz que o **Buffer já está integrado** ao 05-Editor e a Metricool adotada |
| Fluxo Buzz → agente → Postiz | Buzz não é deste lote nem está adotado; o 05-Editor já tem o seu fluxo de legenda e postagem |

## Quando usar

- Nenhum uso hoje. Ver `quando_usar` para o gatilho de troca.

## Quando não usar

- Junto com o Buffer ou como medidor ao lado da [[metricool]].
- Self-host para "economizar": o custo real é a aprovação dos apps em cada rede e a operação (Postgres, Redis, Temporal, storage).

## Riscos e custos

- **Política das plataformas** é o risco central (revisão de app, escopos, limites do TikTok).
- **Credenciais OAuth** das redes de clientes no seu servidor, se for self-host.
- **AGPL:** oferecer o Postiz modificado como serviço a clientes obriga a publicar o código.

## Ver também

- [[metricool]] · [[windsor-ai]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app): README, LICENSE, busca de código dos providers, API do GitHub, lidos em 2026-11-26
- [github.com/gitroomhq/postiz-agent](https://github.com/gitroomhq/postiz-agent): API do GitHub e LICENSE, lidos em 2026-11-26
- [postiz.com/pricing](https://postiz.com/pricing), lido em 2026-11-26
- [TikTok — Content Sharing Guidelines](https://developers.tiktok.com/doc/content-sharing-guidelines), lido em 2026-11-26
- `05-Editor`: `README.md` (linha "Postar → rascunhos no Buffer"), `scripts/postar_buffer.py` (existência), lidos em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Postiz
