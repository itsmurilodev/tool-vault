---
titulo: "Vane (ex-Perplexica) — motor de respostas com IA e fontes citadas, self-hosted"
resumo: "Clone self-hosted do Perplexity (MIT, ~38 mil estrelas) sobre SearXNG e LLM local ou de API. Sem commit de código desde abril de 2026 e redundante com a pesquisa nativa dos agentes (WebSearch/WebFetch, deep-research). Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, pesquisa, self-hosted]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Reavaliar só se um produto ou cliente exigir busca com IA hospedada na própria infraestrutura (sem enviar consultas a Perplexity, Google ou ao provedor de busca do agente) e o projeto tiver voltado a ter commits de código."
quando_nao_usar: "Como 'agente pesquisador' do orquestrador: o Claude Code e o Codex já pesquisam com WebSearch/WebFetch e a skill deep-research; pesquisa crítica sem conferir cada fonte; como serviço exposto na internet."
pre_requisito: "Docker, um LLM (Ollama local ou chave de API) e uma exigência real de busca self-hosted."
---

# Vane (ex-Perplexica)

> **Radar: ⛔ evitar.** Resolve um problema que você não tem: os agentes que você usa já pesquisam na web com fontes. E o projeto parou de receber código em abril de 2026.

## O que é

`ItzCrazyKns/Vane` (o endereço antigo `ItzCrazyKns/Perplexica` redireciona para ele). Motor de respostas: busca na web pelo SearXNG, lê as páginas e responde com um LLM, citando as fontes. Roda em Docker (a imagem já traz o SearXNG). Aceita Ollama, Lemonade, OpenAI, Anthropic, Gemini e Groq. Tem modos Speed/Balanced/Quality, busca em discussões e artigos acadêmicos, upload de arquivos, histórico local e uma API HTTP (`docs/API/SEARCH.md`: `GET /api/providers`, `POST /api/search`).

Dados via `gh api` em 2026-11-26: **MIT**, 38.324 estrelas, 4.317 forks, ~50 contribuidores, criado em 2024-04, 393 issues abertas. Última release v1.12.2 em 2026-04-10. Depois disso, o único commit foi uma edição de README em 2026-09-01. O patrocinador citado no README é a Exa (API de busca).

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Antes chamado Perplexica; combina SearXNG, recuperação e LLMs; cita fontes; modos de pesquisa; modelos locais ou externos | ✅ | README |
| "Interface programática de busca: validar contrato" | ✅ existe (`/api/search`); contrato da v1.12.2 | `docs/API/SEARCH.md` |
| "Código disponível gratuitamente" | ✅, e a licença é **MIT** (o relatório não diz qual) | `gh api` |
| "Projeto em evolução" | ❌ **Parado:** sem código desde 2026-04-11, 393 issues abertas | `gh api` (commits e issues) |
| Tavily e Exa como alternativas | ✅ como alternativas; o README diz que suporte a Tavily e Exa "vem em breve" | README |

## Quando usar

- Só no gatilho do `quando_usar`: exigência de busca com IA na infraestrutura própria e o projeto ativo de novo.

## Quando não usar

- **Como pesquisador do orquestrador.** O WebSearch/WebFetch do Claude Code e a skill `deep-research` já fazem busca com fonte. Somar o Vane é manter mais um serviço (Docker, SearXNG, LLM) para o mesmo resultado.
- **Exposto na internet.** Não há autenticação descrita no README, e a API responde a quem alcançar a porta 3000. [INCERTO]: não auditei o código.
- Pesquisa que vai virar decisão sem você abrir as fontes: o próprio relatório cita latência, idioma errado e respostas mal fundamentadas.

## Alternativas

- **O que você já tem:** WebSearch/WebFetch nos agentes e a skill `deep-research`.
- **Busca programática dentro de um produto:** API de busca (Exa ou Tavily) chamada direto pelo código. Não verifiquei preço nem termos delas nesta ficha.
- **Só busca, sem síntese:** SearXNG.

## Riscos e custos

- **Manutenção:** projeto de um mantenedor principal, parado há 7 meses.
- **Custo escondido:** o código é grátis, mas o LLM (local pesa na máquina; API cobra por token) e a hospedagem não.
- **Privacidade relativa:** o SearXNG repassa a consulta aos buscadores; o LLM de API recebe o conteúdo.

## Ver também

- [[cherry-studio]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/ItzCrazyKns/Vane](https://github.com/ItzCrazyKns/Vane): README, `docs/API/SEARCH.md`, releases, commits e issues (via `gh api` em 2026-11-26)
