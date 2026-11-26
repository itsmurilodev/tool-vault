---
titulo: "Agent Autoloop — laço em segundo plano para Claude Code e Codex, disparado por evento e com espera sem custo"
resumo: "Hub local MIT (Node 24+, SQLite, 3 semanas, v1.10.3, ~6,6 mil estrelas) que recebe eventos (cron, issue do GitHub, alerta, HTTP), despacha para um CLI de agente e só chama você por cartão quando há decisão. Concorre com o OpenMausBot, que está em teste. Avaliar: estudar os padrões para o Orquestra, sem instalar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, bots, eventos]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Gatilho 1 (estudo, sem instalar): desenhar no Orquestra trabalho em segundo plano disparado por evento, com espera que não gasta token, retomada da mesma sessão e limite de encadeamento; ler o kernel e o docs/protocol.md. Gatilho 2 (testar): o OpenMausBot não servir para tarefas disparadas por evento (issue nova, alerta, cron) depois do teste de 2 semanas."
quando_nao_usar: "Ao lado do OpenMausBot ou do Grok Bot (mesma camada: delegar e sair); com access full (vira bypassPermissions no Claude Code e danger-full-access no Codex); com merge ou deploy automático pela receita de PR delivery sem sua aprovação; quando um cron ou script determinístico resolve."
pre_requisito: "OpenMausBot avaliado primeiro; Node 24+, Git, um CLI de agente logado; regras em rules.json com access read ou edit; canal de aviso que você usa (desktop, Slack ou Discord)."
---

# Agent Autoloop

> **Radar: ⏳ avaliar.** A arquitetura é boa e explícita (espera sem processo vivo, event sourcing, separação entre código e dado, limite de saltos), mas como produto ocupa o mesmo lugar do [[openmausbot]], que está em teste. Use primeiro como referência de desenho para o Orquestra.

## O que é

`KKKKhazix/agent-autoloop` (autor "Khazix", README principal em chinês, com `README.en.md`). Um hub local, sem servidor na nuvem, que transforma CLIs de agente em laço de segundo plano: um **kernel** determinístico sem dependências de runtime e quatro tipos de plugin trocáveis (fontes de evento, agentes, canais de aviso, entrega CI/CD). Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-11-03; **6.641 estrelas, 1.238 forks, 45 contribuidores**, 5 issues abertas; push em 2026-11-26.
- Licença **MIT**. Última release **v1.10.3** (2026-11-26).
- Agentes embutidos: Claude Code, Codex, ACP, DeepSeek Harness, ZCode e "comando genérico". Fontes: webhook do GitHub e do GitLab, API HTTP, cron. Canais: notificação de desktop (padrão), Feishu, DingTalk, WeCom, Slack, Discord. Não há Telegram nem WhatsApp embutidos.
- Os quatro mecanismos do kernel: **espera sem custo** (o processo do agente sai enquanto espera sua resposta; o estado fica no SQLite), **event sourcing** (estado derivado de um log só de acréscimo), **separação código/dado** (texto externo, como corpo de issue, vai para arquivo de dado, nunca para o prompt; só o `rules.json` decide agente, pasta e acesso) e **disjuntor de saltos** (passou de 8 saltos, para e avisa).
- Acesso por regra: `read`, `edit` (padrão) ou `full`. No plugin do Claude Code isso vira `--permission-mode plan | acceptEdits | bypassPermissions`; no do Codex, `sandbox_mode` `read-only | workspace-write | danger-full-access` com `approval_policy="never"`.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| MIT, Node.js, ACP | Sim (TypeScript; plugin `acp`) | `gh api`, README |
| Node.js 24+ e Git | Sim | README "Get started" |
| Versão 1.10.3 | Sim (2026-11-26) | releases |
| Integrações Codex, Claude Code, ACP, GitHub/GitLab, Slack, Discord, HTTP | Sim | README, tabela de plugins |
| Comandos `check`, `runs`, `why 1`, `wakeups` | Sim | README |
| Limite documentado de encadeamento | Sim: 8 saltos | README, "Hop circuit breaker" |
| Separação entre eventos e instruções | Sim: "Code / data split" | README |
| "Benchmarks próprios não comprovam economia" | Não achei benchmark de economia no README; há contagem de rodadas, tokens e custo em `status` | README |
| O relatório não diz | Instalação é `curl … install.sh \| sh` (ou `irm … \| iex`) a partir do `main`; a saída do CLI e os avisos ainda estão em chinês; as receitas de Feishu, inbox e site foram testadas só com HTTP local e um Feishu falso | README |

## Quando usar

- **Como referência para o Orquestra:** os quatro mecanismos do kernel resolvem problemas que um orquestrador próprio enfrenta (agente parado esperando humano gastando token, retomada depois de queda, injeção vinda de texto de issue, laço de agentes chamando agentes). Ler `docs/protocol.md` antes de escrever algo parecido.
- **Como ferramenta**, só se o OpenMausBot não cobrir trabalho disparado por evento: issue nova vira investigação local, alerta vira diagnóstico com pergunta antes de reiniciar.

## Quando não usar

- Junto com o OpenMausBot ou o Grok Bot: escolha um bot assíncrono (ver [[orquestradores-de-agentes]]).
- Com `access: full` ou com a receita de "PR delivery" fazendo merge e deploy sozinha.
- Para rotina determinística (backup, relatório fixo): cron ou script.

## Como usar

1. Agora: ler o kernel e o protocolo; anotar no Orquestra o que copiar como ideia.
2. Se for testar: rodar `agent-autoloop try` numa máquina ou conta sem credenciais sensíveis, com uma regra só, `access: edit`, numa pasta de teste.
3. Validar com `agent-autoloop check` e `emit … --dry-run` antes de ligar uma fonte externa.

## Riscos e custos

- **Instalador por pipe** a partir do `main` e atualização automática por `agent-autoloop update`. Ler o script antes.
- **Idioma:** CLI e avisos em chinês; receitas com fuso Asia/Shanghai por padrão.
- **Maturidade:** 3 semanas, release diária. A segurança depende do `access` de cada regra; `read` não esconde segredo legível no disco (o próprio protocolo diz para isolar com usuário de sistema ou contêiner).
- **Custo:** o hub é grátis; cada rodada consome a franquia do CLI de agente.

## Ver também

- [[orquestradores-de-agentes]] · [[openmausbot]] · [[anymodelbot]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop): `README.en.md`, `docs/protocol.md`, `plugins/claude/agent.ts`, `plugins/codex/agent.ts`, releases (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.2, tratado como dado
