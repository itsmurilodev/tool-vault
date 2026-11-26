---
titulo: "Langfuse — tracing, custo e avaliação de chamadas de LLM, sobre OpenTelemetry"
resumo: "Plataforma de observabilidade de LLM e agentes (traces, tokens, custo, prompts versionados, evals), núcleo MIT e pastas ee/ comerciais, da ClickHouse desde jan/2026. Não concorre com o Sentry do ADR-001 (erro de aplicação): mede chamadas de modelo e entra pelo mesmo OpenTelemetry. Sem feature com LLM em produção hoje. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/infraestrutura, infra/observabilidade, llm, agentes]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: infraestrutura
natureza: ferramenta
quando_usar: "Gatilho: uma feature de produto (Encaixe, AsyncHub ou cliente) chama API de LLM em produção e surge a pergunta 'quanto custa por usuário, qual prompt piorou, por que esta resposta saiu assim'; ou o Orquestra precisa de traces por agente além do que já mostra. Começar pelo Cloud Hobby (EU) ou pelo Docker Compose local, instrumentado por OpenTelemetry."
quando_nao_usar: "Para erro de aplicação (é o Sentry do ADR-001); quando o projeto já usa Sentry e o monitoramento de agentes do Sentry responde a pergunta (uma plataforma por projeto); self-hosting em produção sem quem mantenha Postgres + ClickHouse + Redis + S3; com dado pessoal de cliente no trace sem mascaramento (recurso EE) nem base legal."
pre_requisito: "Uma feature com LLM em produção e a pergunta de custo ou qualidade escrita; instrumentação por OpenTelemetry (regra do ADR-001)."
---

# Langfuse

> **Radar: ⏳ avaliar.** É a referência aberta de observabilidade de LLM e entra pelo OpenTelemetry, então não briga com o ADR-001. Mas observa chamadas de modelo, e nenhum produto seu faz isso em produção ainda.

## O que é

`langfuse/langfuse`: plataforma para registrar cada chamada de modelo e cada passo de agente (trace), com tokens, custo, latência, versão do prompt, scores de avaliação e datasets. Tem SDK Python e JS/TS, ingestão OpenTelemetry e, recentemente, um AI Gateway (beta). Dados verificados em 2026-11-26:

- ~37,9 mil estrelas, 4.333 forks, ~239 contribuidores, criado em 2023-05-18; release **v4.87.0** em 2026-11-26 (ritmo quase diário).
- **Licença:** o GitHub mostra `NOASSERTION` porque é dupla. Lendo o `LICENSE`: tudo fora de `ee/`, `web/src/ee/`, `worker/src/ee/` e `packages/shared/src/server/ee/` é **MIT**; o que está nessas pastas segue `ee/LICENSE` (comercial). Copyright "2023-2026 ClickHouse, Inc."
- **Dono:** a ClickHouse comprou a Langfuse (anúncio em 2026-01-16). Os dois lados dizem que o núcleo segue MIT e o Cloud continua.
- **Self-host Open Source (grátis):** todos os recursos centrais, sem limite de uso. **Só no Enterprise (preço sob consulta, vendido junto com ClickHouse Cloud/BYOC):** mascaramento de dado no servidor, RBAC por projeto, gestão de retenção, audit log, SCIM/Admin API, armazenamento S3 externo de mídia, relatórios SOC 2/ISO.
- **Self-host exige:** containers Web e Worker + PostgreSQL + Redis/Valkey + ClickHouse + S3/blob. O Docker Compose serve para teste numa VM, sem alta disponibilidade nem backup (doc de self-hosting).
- **Cloud (langfuse.com/pricing, 2026-11-26):** Hobby grátis com 50 mil unidades/mês e 30 dias de acesso; Core US$ 29/mês (100 mil unidades, 90 dias); Pro US$ 199/mês (3 anos); Enterprise US$ 2.499/mês. Excedente US$ 8 por 100 mil unidades. Regiões US, EU ou Japão.

### Coerência com o ADR-001

- O [[adr-001-observabilidade]] decide **erro de aplicação** (stack trace, release, frequência): Sentry no free tier, instrumentado por OpenTelemetry. O Langfuse responde **outra pergunta** (o que o modelo recebeu, respondeu, custou e se ficou bom). Não substitui o Sentry.
- A regra do ADR que vale aqui é "nada de SDK proprietário onde OTel resolver": o Langfuse aceita OTLP em todas as edições, e o Claude Agent SDK (que o Orquestra usa) exporta traces, métricas e eventos por OpenTelemetry (`OTEL_TRACES_EXPORTER`, traces em beta com `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`). Instrumentar por OTel mantém a troca barata.
- A outra regra, "uma plataforma por projeto", pede um passo antes: o Sentry tem monitoramento de agentes (chamadas de LLM, tokens e custo, em docs.sentry.io/product/agents). Num projeto que já tem Sentry, testar isso primeiro; Langfuse só se faltar avaliação, dataset ou versionamento de prompt. Não confirmei o que entra no free tier do Sentry: [INCERTO].
- O ADR-001 continua **proposta**; a ficha não muda isso.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "Tracing, custos, versionamento de prompts, avaliações e observabilidade" | Confere (README e site). |
| "Self-hosting ou cloud; possíveis recursos comerciais" | Confere: núcleo MIT, pastas `ee/` comerciais; lista do que é EE acima. |
| "Confirmar licença" | Feito: dupla, não "MIT" puro como o `NOASSERTION` esconde. **Faltou no relatório:** a compra pela ClickHouse (jan/2026). |
| Prioridade "Alta" | Não para o seu estágio: sem chamada de LLM em produção, não há o que observar. O próprio relatório diz "quando o tracing de produção justificar". |

## Quando usar

- Feature com LLM em produção e pergunta concreta de custo por usuário, regressão de prompt ou resposta ruim que você precisa reconstruir.
- Medir o "custo por tarefa aprovada" do Orquestra, se a conta por assinatura (janelas de uso) deixar de bastar e você passar a usar API paga por token.

## Quando não usar

- Rastrear exceção: Sentry ([[observabilidade]]).
- Projeto sem LLM em produção.
- Junto com o monitoramento de agentes do Sentry no mesmo projeto, sem ter provado que um só não basta.

## Como usar

1. Primeiro o Cloud Hobby na região EU, com dado anonimizado, para ver se a pergunta é respondida.
2. Instrumentar por OpenTelemetry (ou pelo SDK, sabendo que isso cria acoplamento).
3. Self-host só se houver motivo (dado sensível, volume) e alguém para manter quatro serviços.

## Riscos e custos

- **Dado pessoal:** trace guarda prompt e resposta inteiros. Com dado de cliente, isso é tratamento de dado pessoal (LGPD) e, no Cloud, transferência internacional. Mascaramento no servidor é recurso Enterprise.
- **Operação:** self-host com ClickHouse + Postgres + Redis + S3 é infraestrutura de verdade para uma equipe de duas pessoas.
- **Dono novo:** ClickHouse desde jan/2026; o Enterprise já vem amarrado ao ClickHouse Cloud. O MIT do núcleo protege o fork.
- **Ritmo:** release quase diária; fixar versão no self-host.

## Ver também

- [[adr-001-observabilidade]] · [[observabilidade]] · [[promptfoo]] · [[engenharia-de-contexto-e-avaliacao-de-agentes]]
- [[categoria-infraestrutura]] · [[catalogo-do-radar]]

## Fontes

- [github.com/langfuse/langfuse](https://github.com/langfuse/langfuse): metadados, `LICENSE` e releases via `gh api` (lidos em 2026-11-26)
- [langfuse.com/pricing](https://langfuse.com/pricing) e [langfuse.com/pricing-self-host](https://langfuse.com/pricing-self-host) (lidos em 2026-11-26)
- [langfuse.com/self-hosting](https://langfuse.com/self-hosting): componentes exigidos (lido em 2026-11-26)
- [langfuse.com/blog/announcing-acquisition](https://langfuse.com/blog/announcing-acquisition) e [ClickHouse acquires Langfuse](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability) (jan/2026, lidos via busca em 2026-11-26)
- [Agent SDK — Observability with OpenTelemetry](https://code.claude.com/docs/en/agent-sdk/observability) (lido em 2026-11-26)
- [docs.sentry.io/product/agents](https://docs.sentry.io/product/agents/) (lido em 2026-11-26)
- `~/Projetos/orquestra/package.json`: usa `@anthropic-ai/claude-agent-sdk` (lido em 2026-11-26)
