---
titulo: "OpenBot (Nightly Labs / openbot.run) — time de agentes persistentes num app, rodando 12 CLIs em acesso total"
resumo: "App desktop (macOS, Windows, Linux) e servidor que rodam Codex, Claude Code, Grok, Cursor, Gemini e outros CLIs como colegas persistentes, com filas, navegador e mensagens entre agentes. Licença PolyForm Noncommercial (uso pela Async é comercial e paga) e agentes sempre em danger-full-access. Evitar enquanto o OpenMausBot estiver em teste."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, bots]
status: ativo
atualizado: 2026-11-15
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: plataformas-de-agentes
natureza: ferramenta
quando_usar: "Reavaliar só se o OpenMausBot falhar e você precisar de bots rodando num servidor próprio (VPS isolado, sem seus logins), onde o acesso total do agente fica contido; com licença comercial paga."
quando_nao_usar: "No seu Mac de trabalho: todo agente roda com acesso total e sem confirmação por ação, por decisão de produto; em trabalho da Async sem licença comercial; ao lado do OpenMausBot ou do Grok Bot."
pre_requisito: "Licença comercial (Starter €7,20 a €10/mês por pessoa, grátis até 2026-12-01); máquina ou VPS isolado sem credenciais sensíveis."
---

# OpenBot (Nightly Labs)

> **Radar: ⛔ evitar (por enquanto).** É o concorrente mais completo do [[openmausbot]] em número de agentes, mas tem duas travas para você: **todo agente roda com acesso total, sem confirmação**, e a licença **não permite uso comercial** sem pagar.

Não confunda com o [[openbot-copilotkit]], que tem o mesmo nome e outro propósito.

## O que é

- Repositório [`nightly-labs/openbot`](https://github.com/nightly-labs/openbot), da **Synthetify Labs** (Polônia). Site: openbot.run.
- **Licença PolyForm Noncommercial 1.0.0**: código visível, mas uso comercial exige licença paga. Versões até 0.1.11 eram Apache-2.0. Contribuidores externos assinam CLA.
- Números de 2026-11-15 (API do GitHub): criado em 2026-08-12, ~7,8 mil estrelas, ~48 contribuidores, **2.680 issues abertas**, release `v0.71.0` de 2026-11-14 (release quase diária). Dois autores fazem a maior parte dos commits.
- Roda como **app desktop** (macOS 13+, Windows 10+, Linux AppImage), **servidor Linux** sem tela (systemd ou Docker) acessado pelo app, pelo iPhone ou por `openbot.run/app`, ou em servidor hospedado por eles.
- Agentes suportados: Codex (App Server), Claude Code, Grok, OpenCode, Gemini, Cursor, Cline, Kimi, Devin, GitHub Copilot, Mistral Vibe, Hermes e endpoints OpenAI-compatíveis (Ollama, LM Studio). Cada agente usa a assinatura do próprio provedor.
- O que oferece:
  - Agentes persistentes, cada um com workspace e conversa próprios, e compactação automática de contexto.
  - Fila FIFO de mensagens com pausa e retomada.
  - Mensagens e transferência de arquivos entre agentes.
  - Canais com um dono da tarefa e delegação explícita.
  - Navegador embutido e computer use opcional.

## O ponto que decide

O README avisa: os agentes rodam com `danger-full-access` e `approvalPolicy: never`. Leem e alteram arquivos, rodam comandos, usam a rede e controlam o navegador **sem confirmar cada ação**, depois de um consentimento único na primeira execução. Os mantenedores chamam isso de "decisão atual de produto, não uma fronteira de segurança".

Compare com o [[openmausbot]], que tem níveis Ask, Auto-accept edits e Approve for me (embora também comece em Full access).

## Preço (openbot.run/pricing, 2026-11-15)

| Item | Preço |
| --- | --- |
| Uso pessoal e não comercial, no seu computador | Grátis, sem recurso bloqueado |
| Licença comercial Starter (1 pessoa) | €10/mês ou €7,20/mês no anual. A página diz "grátis até 2026-12-01" |
| Licença comercial Team | €25/mês ou €18/mês no anual (2 pessoas; +€10,80 por pessoa extra) |
| Servidor hospedado Starter / Standard / Pro | €30 / €50 / €100 por mês (−20% no anual) |

Trabalho da Async Studio (código de cliente, suporte, conteúdo do estúdio) é uso comercial: precisa da licença.

## Quando usar

- Só se o OpenMausBot não servir **e** você quiser bots num servidor próprio, ligado o tempo todo, com o Mac desligado. Num VPS isolado, sem as suas credenciais, o acesso total fica contido naquela máquina.

## Quando não usar

- No Mac em que você trabalha, com banco, e-mail, SSH e chaves de produção: qualquer prompt injection vira comando executado sem pergunta.
- Para trabalho da Async sem licença comercial.
- Junto com OpenMausBot ou Grok Bot: os três são a mesma camada (bots assíncronos). Escolha um.

## Riscos e custos

- Licença source-available: dá para ler o código, mas não é open source pela definição da OSI, e a licença já mudou uma vez (Apache → PolyForm).
- 2.680 issues abertas com release diária: muita mudança, risco de quebra.
- Contas opcionais por código de e-mail, com API em Cloudflare Workers; o app mobile tem analytics (OpenPanel).

## Ver também

- [[orquestradores-de-agentes]] · [[openmausbot]] · [[grok-bot]] · [[openbot-copilotkit]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [README e LICENSE de nightly-labs/openbot](https://github.com/nightly-labs/openbot) e API do GitHub — 2026-11-15.
- [openbot.run](https://openbot.run) e [preços](https://openbot.run/pricing) — 2026-11-15.
