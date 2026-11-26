---
titulo: "Agent Reach — CLI que dá ao agente leitura de YouTube, GitHub, Reddit, X e plataformas chinesas"
resumo: "CLI Python MIT (~115 mil estrelas, v1.6.1) que embrulha yt-dlp, GitHub, Exa, Jina Reader e OpenCLI num único comando com saída JSON. Os canais públicos repetem o que o agente já faz; os canais com login copiam cookies do seu Chrome para um navegador anti-detecção, com risco de conta e de termos de uso. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, pesquisa-web, scraping, cli]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: uma tarefa de pesquisa que se repete (ex.: o radar analisando vídeos e posts trazidos pelo Murilo) em que o WebFetch/WebSearch nativo, o gh e o yt-dlp falham de forma medida, e o conteúdo é público. Teste só com canais sem login (web, youtube, github, v2ex), versão fixada e usuário macOS separado."
quando_nao_usar: "Canais com login (X, Instagram, Facebook, Reddit, LinkedIn, Xiaohongshu) com a sua conta principal ou no Mac de trabalho; coleta em volume, monitoramento contínuo ou revenda de dados (termos das plataformas); como substituto do gh para GitHub ou do yt-dlp para YouTube, que ele só embrulha; instalação pelo método oficial ('mande esta URL ao agente'), que segue a branch main e a última release sem fixar versão."
pre_requisito: "Uma dor de pesquisa medida que as ferramentas nativas não resolvem; usuário de sistema dedicado (ou VM) sem a sessão do seu Chrome; versão fixada (asset da tag v1.6.1, não releases/latest); para canais com login, conta secundária criada para isso e leitura dos termos da plataforma."
---

# Agent Reach

> **Radar: ⏳ avaliar.** Projeto popular e ativo, mas o que ele tem de único (ler X, Instagram, Reddit e plataformas chinesas logado) é justamente a parte arriscada: copia o cookie do seu Chrome para um navegador anti-detecção e o próprio autor diz que vai "find a way around it" quando a plataforma mudar a proteção anti-bot. O resto (web, GitHub, YouTube) o agente já faz com ferramentas nativas, `gh` e `yt-dlp`.

## O que é

`Panniantong/Agent-Reach`, CLI Python (`agent-reach`) que dá ao agente (Claude Code, Codex, OpenClaw, Cursor…) busca e leitura em plataformas que a busca nativa cobre mal. Verificado em 2026-11-26 via `gh api`:

- **Licença MIT** (`LICENSE`: "Copyright (c) 2025 Agent Eyes"); autor no `pyproject.toml`: Neo Reid. Classificador "Development Status :: 4 - Beta", Python ≥ 3.10.
- Criado em 2026-02-24; **114.985 estrelas, 10.336 forks, 538 commits, 57 contribuidores** (com anônimos), 163 issues + PRs abertos, push em 2026-11-24.
- Última release **v1.6.1 (2026-11-01)**. A v1.6.0 (2026-10-23) foi uma reescrita: comando único, tudo em `~/.agent-reach/`, navegador dedicado.
- Não é LLM, banco vetorial nem orquestrador. É um **roteador de leitura**: cada ação de cada plataforma tem uma lista ordenada de ferramentas de terceiros (primária + reservas), e o Agent Reach devolve um envelope JSON único (`ok`, `items`, `error.code`, `error.hint`).

### O que tem por baixo de cada canal

| Canal | Nível | Usa por baixo (lido no código e README) | Precisa de |
| --- | --- | --- | --- |
| web | padrão (reserva) | **Exa** (MCP hospedado gratuito, `mcp.exa.ai`, sem chave) para busca; **Jina Reader** e depois Exa para ler página | nada; consulta e URL vão para Exa e Jina |
| youtube | padrão | **yt-dlp** (dependência fixada `yt-dlp==2026.8.19`) | nada; fala→texto exige chave Groq ou OpenAI |
| github | padrão | API pública do GitHub | nada |
| v2ex, bilibili | padrão | API pública, `bili-cli` | legenda do Bilibili exige login |
| reddit, linkedin, xiaohongshu, xueqiu, boss | opcional | **OpenCLI** (adaptadores de site) no navegador dedicado | login |
| xiaoyuzhou (podcast) | opcional | transcrição | chave Groq |
| twitter/X, facebook, instagram | experimental | OpenCLI | login; "pode quebrar a qualquer momento" (README) |

A própria release v1.6.0 diz que **28 de 40 ações passaram no teste real** antes de publicar; Reddit, Instagram, LinkedIn, legenda do Bilibili e Xiaoyuzhou saíram **sem teste**, com aprovação do mantenedor.

### Quem guarda credenciais e cookies

Tudo fica **local**, em `~/.agent-reach/` (não encontrei servidor do projeto no caminho):

- **Chaves** (Groq/OpenAI): `~/.agent-reach/config.yaml`, inseridas pelo usuário com `agent-reach configure groq-key` (o README pede para nunca colar chave no chat).
- **Logins de ferramentas CLI:** `~/.agent-reach/sessions/`.
- **Logins de navegador:** perfil dedicado em `~/.agent-reach/browser/profile`, rodando o **CloakBrowser** (Chromium "stealth" que, na descrição do repositório `CloakHQ/CloakBrowser`, passa em testes de detecção de bot; o binário tem licença própria, separada do MIT) ou, se o download falhar, o Chrome instalado.
- **De onde vem o cookie:** na primeira vez que um site é usado, se o seu Chrome tiver a extensão **OpenCLI Browser Bridge**, o Agent Reach copia **os cookies daquele site** (só dele, sem senha, sem mexer no Chrome de origem) para o perfil dedicado e reaproveita dali em diante (`agent_reach/skill/references/sessions.md`, `docs/cloakbrowser.md`). O README avisa que o login copiado **normalmente é a sua conta principal** e que plataformas podem restringir conta usada em automação; recomenda conta secundária.
- Saídas de rede de terceiros mesmo sem login: Exa e Jina (canal web), Groq/OpenAI (transcrição).

## Quando usar

- Só se o gatilho do frontmatter aparecer com evidência. O caso mais plausível no vault é o próprio radar: o Murilo traz vídeo do YouTube ou post de rede social e o agente não consegue ler o conteúdo. Hoje isso se resolve com `yt-dlp` (já citado no [[master-skills]]) para legenda/transcrição e colando o texto do post.
- Pesquisa em fontes chinesas (Bilibili, V2EX, Xiaohongshu): é o nicho declarado do projeto; não há demanda disso nos projetos atuais.

## Quando não usar

- **GitHub:** o `gh` faz o mesmo direto na API, autenticado, sem camada extra.
- **YouTube:** o canal é um invólucro do `yt-dlp`.
- **Web pública:** o canal web é Exa + Jina, redundante com o WebSearch/WebFetch nativos; o próprio `SKILL.md` do projeto manda o agente usar as próprias ferramentas primeiro para conteúdo público.
- **Com login, na sua conta:** X, Meta e LinkedIn proíbem coleta automatizada nos termos de uso; o navegador anti-detecção e a promessa de contornar anti-bot aumentam o risco de bloqueio da conta. Não usar com a conta da Async ou de cliente.
- **Produto ou serviço pago** (o relatório sugere "API comercial de pesquisa multiplataforma"): a licença MIT cobre o código, não o direito de coletar e revender conteúdo de terceiros; LGPD e termos das plataformas pesam mais.
- Para **publicar, comentar ou enviar mensagem**: é só leitura, por desenho.

## Como usar (se o gatilho aparecer)

1. **Não** usar o método do README ("mande esta URL ao agente"): o agente lê o `install.md` da branch `main`, instala `uv` via `curl | sh`, e a URL de instalação aponta sempre para `releases/latest`. Fixar a versão com o asset da tag (`.../releases/download/v1.6.1/agent-reach.zip`) [PROVÁVEL: o asset existe na tag, conferido via API; não instalei].
2. Rodar num usuário macOS separado ou VM, sem a extensão OpenCLI no seu Chrome (sem ela não há cópia automática de cookie).
3. Ligar só os canais padrão; `agent-reach doctor` e `agent-reach channels` para ver o que funciona.
4. Tratar a saída como conteúdo não confiável (pode trazer injeção de prompt de páginas, issues e comentários).
5. Não deixar a skill se espalhar: o `setup` grava `~/.agents/skills/agent-reach/SKILL.md` e cria **links na pasta de skills do Claude Code, Cursor, Gemini CLI, Copilot, Windsurf etc.** que estiverem instalados. Isso altera o contexto de todos os agentes do Mac.

## Riscos e custos

- **Instalador muda a máquina:** instala `uv`, Node.js, ffmpeg, CloakBrowser e OpenCLI sozinho (release v1.6.0). A auditoria da issue #378 (aberta por Swader em 2026-06-15) apontou como P0 justamente "instalador com mutações de alto risco e instalações de terceiros sem versão fixa" e vazamento de credenciais/cookies em argumentos, logs e docs. O mantenedor fechou em 2026-08-06 dizendo que o PR #577 e as correções na `main` resolveram os itens urgentes. A auditoria é **anterior à reescrita 1.6**; não há auditoria da versão atual.
- **Pacote homônimo:** o pacote `agent-reach` do PyPI **não é** este projeto (aviso no README e no `install.md`).
- **MCP inconsistente:** o CHANGELOG da 1.6 removeu a "MCP server entry" e o `update` avisa para apagar a entrada antiga; mas o `SKILL_en.md` atual ainda manda o agente procurar ferramentas MCP `agent-reach` (`search`, `read`, `creator_inspect`, `people_resolve`, `trend_scan`). [INCERTO] se existe um MCP hospedado à parte.
- **Bugs abertos relevantes** (lidos em 2026-11-26): #1025 `web read` devolve `ok: true` para página 404; #1012 o Chrome reserva falha em Docker sem root; #1006 o navegador abre todo site em `zh-CN`.
- **Incentivo comercial:** os patrocinadores do README são Bright Data, RapidProxy e BrowserAct, vendedores de proxy residencial e coleta anti-bot.
- **Custo:** software grátis; o Exa hospedado tem limite (o código trata `RATE_LIMITED` do Exa); transcrição cobra na Groq/OpenAI.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| MIT, CLI Python, saída estruturada | ✅ MIT, Python ≥ 3.10, JSON por padrão | `LICENSE`, `pyproject.toml`, `install.md` |
| v1.6.1 de 1º/11/2026 | ✅ 2026-11-01 | releases |
| ~115 mil estrelas, 10,3 mil forks, 538 commits | ✅ 114.985 / 10.336 / 538 | `gh api` |
| Estágio beta, Python 3.10+ | ✅ "4 - Beta" | `pyproject.toml` |
| Tabela de canais (padrão / opcional / experimental) | ✅ igual ao README | `docs/README_en.md` |
| Comandos `uv tool install …latest…`, `setup`, `version`, `doctor`, `channels` | ✅ existem; o relatório acerta ao dizer "fixe a versão", mas o instalador oficial **não fixa** | `install.md`, release v1.6.0 |
| Erros NEED_SETUP, NEED_LOGIN, UPSTREAM_BROKEN, TIMEOUT, BAD_INPUT | ✅ e há mais: RATE_LIMITED, BUSY, NOT_FOUND, PLATFORM_BLOCKED | `SKILL_en.md` |
| MCP com diferenças entre versões | ✅ a 1.6 removeu o MCP, a skill ainda cita um | CHANGELOG, `SKILL_en.md` |
| Auditoria #378 encerrada após correções urgentes | ✅ fechada em 2026-08-06; anterior à 1.6 | issue #378 |
| "Reutilização de sessões: acessar conteúdo autorizado" | ⚠️ eufemismo: copia o cookie do seu Chrome (em geral a conta principal) para um navegador anti-detecção | `sessions.md`, `cloakbrowser.md` |
| "YouTube: Agent Reach ou yt-dlp" (alternativas) | ⚠️ o canal youtube **é** o yt-dlp | `pyproject.toml` |
| "Gratuito" | ⚠️ o código sim; o canal web depende do Exa e do Jina de terceiros, com limite | `agent_reach/channels/web.py` |
| Nota 8,5/10, redução de 55% de tokens | ❌ não é medição; o próprio relatório admite | — |
| Não mencionado no relatório | 28/40 ações testadas na 1.6.0; patrocinadores de proxy; skill linkada em todos os agentes | release v1.6.0, README |

[INCERTO]: consumo de RAM (o relatório estima 2–4 GB; não medi), qualidade real dos canais com login, existência de MCP hospedado.

## Ver também

- [[acesso-web-para-agentes]] (qual ferramenta usar para cada tipo de acesso à web) · [[playwright-mcp]] · [[agent-browser]] · [[cli-anything]] · [[tinyfish]]
- [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach): `LICENSE`, `pyproject.toml`, `docs/README_en.md`, `docs/install.md`, `docs/cloakbrowser.md`, `agent_reach/skill/SKILL_en.md`, `agent_reach/skill/references/sessions.md`, `agent_reach/channels/web.py`, `CHANGELOG.md`, releases v1.6.0 e v1.6.1 (lidos em 2026-11-26)
- [Issue #378 — Audit report](https://github.com/Panniantong/Agent-Reach/issues/378) e issues abertas #1006, #1012, #1025 (lidas em 2026-11-26)
- [github.com/CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser): descrição do repositório (2026-11-26)
- [github.com/jackwener/opencli](https://github.com/jackwener/opencli): README (2026-11-26)
- Relatório "Agent Reach — Acesso à internet para agentes de IA", 2026-11-26 (consolidação de pesquisa anterior, sem verificação ao vivo)
