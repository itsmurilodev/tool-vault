---
titulo: "CLI-Anything (HKUDS) — gera uma CLI para agentes a partir do código de um software"
resumo: "Plugin Apache-2.0 do laboratório HKU que manda o agente analisar o código de um software (de código aberto ou interno, ou o SDK e a documentação de uma API) e escrever uma CLI Python com JSON, mais um hub de 103 CLIs prontas. A promessa 'qualquer ferramenta' é mais estreita: depende de ter fonte ou documentação acessível, e a generalização para software fechado está pendente no roadmap. Avaliar, sem gatilho hoje."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, cli, mcp]
status: ativo
atualizado: 2026-11-20
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: um agente precisa operar um software que só tem interface gráfica, sem CLI, API ou MCP adequados, e do qual temos o código-fonte (aberto ou interno) ou o SDK/documentação, e a tarefa se repete; aí gerar a CLI, ou instalar a do hub se já existir, em ambiente isolado e com a versão fixada. Dependências e acesso variam por entrada (conta, OAuth, licença, login local)."
quando_nao_usar: "Software fechado sem código, SDK ou documentação acessível, e SaaS sem entrada no hub (Instagram e Buffer têm API oficial, mas nenhuma CLI no hub; para eles, a API direta resolve): o método parte da fonte e a generalização para software fechado continua no roadmap; ferramentas que já têm CLI ou API própria (FFmpeg, Remotion, artisan do Laravel, Prisma); instalar CLI do hub direto no Mac de trabalho sem ler o código; modelos pequenos (o próprio README exige modelo de fronteira)."
pre_requisito: "Um software com interface só gráfica e fonte, SDK ou documentação acessível, e uma tarefa repetida que justifique o custo; Python 3.10+ e o software-alvo instalado (ou a conta/credencial da API); sandbox ou conta de teste para rodar o que a CLI gerada executa."
---

# CLI-Anything

> **Radar: ⏳ avaliar.** Ideia boa e projeto ativo, mas "conectar a qualquer ferramenta" depende de ter código, SDK ou documentação acessível; nos nossos projetos quase tudo já tem CLI, API ou MCP, e o gatilho (GUI sem interface adequada) não existe hoje.

## O que é

`HKUDS/CLI-Anything`, "Making ALL Software Agent-Native", hub em `clianything.cc` (README aponta também `hkuds.github.io/CLI-Anything`). Verificado via `gh api` em 2026-11-20: **Apache-2.0**, ~61,3 mil estrelas, 5,5 mil forks, **120 contribuidores** (API paginada), **102 issues e 175 PRs abertos** (277 é o total combinado que o GitHub mostra como "issues abertas"), criado em 2026-03-08, push em 2026-11-20, última release `v0.4.0` (2026-06-25). O relatório técnico do arXiv (2606.03854) é **dos próprios autores**, não uma avaliação independente.

**Quem faz:** a organização HKUDS é o "Data Intelligence Lab@HKU" (Universidade de Hong Kong). **Não é o mesmo grupo do [[craft-anything]]**, que é de `storytold`/ArtCraft; só o nome ("Anything") confunde. O 61 mil de estrelas em 8 meses pede cautela com os números de marketing (testes "2.461 passando" são do próprio README).

## Como funciona de verdade

1. **É um plugin/skill para o seu agente** (Claude Code, Codex, Cursor, OpenClaw, etc.), não um serviço. Você roda `/cli-anything <pasta-ou-repo-do-software>` e o seu agente, com o seu modelo e os seus tokens, segue o playbook `HARNESS.md` em **7 fases**: analisa o código-fonte, desenha a arquitetura da CLI, implementa, planeja testes, escreve testes, documenta e **empacota, instala e verifica localmente** (`pip install -e .` e `which cli-anything-<software>`; a descrição do comando, `cli-anything-plugin/commands/cli-anything.md` L79-L85, não faz upload automático ao PyPI, embora o título da fase diga "PyPI Publishing"). Gera uma CLI Python (Click) com `--json`, REPL, estado de projeto e um `SKILL.md`.
2. **Parte de fonte ou documentação acessível.** O `HARNESS.md` abre com "GUI-to-CLI for **Open Source** Software", mas o método analisa o código que o agente consegue ler (pode ser interno) e o README também descreve usar o SDK ou a documentação de uma API ("Unify scattered APIs into one CLI"). O README admite: "Relies on available source code" e que a qualidade cai muito se só houver binário compilado; "Requires strong foundation models" (cita Claude Opus/Sonnet 4.6 e GPT-5.4); pode exigir `/refine` várias vezes.
3. **A CLI não reimplementa o software:** gera arquivos de projeto válidos e chama o software real para renderizar (LibreOffice, Blender, melt, FFmpeg). Por isso o software tem que estar instalado.
4. **O hub** (`pip install cli-anything-hub`, `cli-hub install <nome>`) lista CLIs já prontas: **79 no catálogo principal (`registry.json`)**, que **inclui entradas da comunidade** e não só do núcleo do projeto (Blender, GIMP, Audacity, Kdenlive, Shotcut, LibreOffice, Obsidian, n8n, Mailchimp, Zoom, Joplin, Ollama, ComfyUI, QGIS, FreeCAD, draw.io, Exa, Stata, NotebookLM *experimental*...), e **24 "públicas" (`public_registry.json`)**, CLIs de terceiros já existentes (Shopify, Sentry, Contentful, Sanity, 1Password CLI, ElevenLabs, Suno, Google Veo, Android CLI, X/Twitter scraper...). Total 103, conferidos por mim nos dois JSON.
5. **SaaS e software fechado:** o README descreve "unificar APIs" (você dá a documentação ou o SDK e a CLI embrulha os endpoints), e o hub já tem entradas assim (Mailchimp, Exa, Zoom, e a de Stata, que exige licença do Stata). Mas o item "Support packaging APIs for closed-source software and web services into CLIs" está **desmarcado no roadmap**: a generalização para software fechado e serviços web segue pendente. **Dependências e acesso variam por entrada**: Zoom exige app OAuth, Stata exige licença, o NotebookLM (experimental) exige um login local e a CLI `notebooklm`. Continua **sem entrada para Instagram, Buffer, FFmpeg e Remotion** nos dois registros (busquei por nome). Não há regra única para as CLIs de SaaS: umas embrulham a API oficial e exigem chave/OAuth (Zoom); a do NotebookLM usa a biblioteca não oficial `notebooklm-py` com sessão local; a de Stata executa o software licenciado instalado na máquina. Conferir entrada por entrada.

**Quanto de "qualquer ferramenta" se sustenta:** software com GUI e fonte acessível (código aberto ou interno), sem API: sim, com ressalvas de qualidade. Software ou serviço com SDK e documentação de API: parcialmente, e um MCP ou um `curl` bem escrito pode resolver igual. Software fechado sem código, SDK ou documentação: não; só binário compilado: a qualidade cai muito (README).

## Qualidade e relatos reais

- Issue #154 (aberta, março): usuário relata que a CLI gerada para um app Electron com Kimi-K2.5 ficou "mais simples e pouco precisa", com comandos que não executam. A issue **confirma o relato, mas não determina a causa** (modelo, complexidade do app ou o método): o autor passou uma pasta de código (`./my_electron_app_code`) e, num comentário, disse tratar-se de app empresarial não aberto. Não prova falta de acesso ao código.
- As correções de **segurança** nas CLIs estão **documentadas** no histórico do README e nos PRs: injeção de caminho no Script-Fu do GIMP, travessia de diretório e symlink no Sketch (**PR #304, incorporado**), XML sem `defusedxml` (**PR #296, incorporado**), codec não validado no melt. É sinal de que o código gerado precisa de revisão, e de que a equipe corrige.
- Não achei benchmark independente de taxa de sucesso (o próprio roadmap lista "benchmark suite" como pendente). [INCERTO] qualidade média das CLIs do hub além das demos.

## Comparação com o que já temos

| | Faz o quê | Quando o CLI-Anything ganha | Quando é redundante |
|---|---|---|---|
| **MCP / conectores** ([[conectores]]) | Protocolo padrão para ligar agente a serviço. Em conector remoto, a **conexão do Claude parte da infraestrutura da Anthropic, e o servidor MCP remoto roda no provedor** | Software local só com GUI que não tem MCP; saída JSON e REPL estáveis | SaaS com conector verificado (Notion, Drive, Sentry); o custo de contexto das ferramentas em cada caso eu **não medi** |
| **Browser e Computer Use do Orquestra** | Operam a interface como uma pessoa, em qualquer site ou app | App desktop usado muitas vezes, onde uma CLI estável deve ser mais rápida e mais barata que clicar (**sem medição**) | SaaS fechado e tarefa única: o navegador resolve sem gerar nada |
| **Playwright CLI / MCP** ([[playwright-mcp]]) | Automação de navegador, adotada | Não compete: o hub tem `browser` (via DOMShell, extensão do Chrome) e `clibrowser` (outro projeto, em Rust, entrada separada); ambos redundantes com Playwright | Sempre que for web |
| **Agent-Browser** ([[agent-browser]]) | Evitar (Playwright cobre melhor) | — | Mesmo veredito para o `browser` do hub (DOMShell) e o `clibrowser` |
| **Skill + `curl`/SDK** | Uma skill ensina o agente a chamar a API | Quando a API é boa, tende a ser mais simples de manter que uma CLI gerada (**sem medição**) | Serviço com API boa |

Resumo: ganha em **software de código aberto só-GUI** que o agente precisa operar com frequência; é redundante nos três casos que mais pesam para a Async (SaaS, ferramenta com CLI/API própria, tarefa web).

## Encaixe por projeto

| Projeto | Exemplo concreto | Veredito |
|---|---|---|
| **05-Editor** | FFmpeg e Remotion já têm CLI própria e estão no fluxo; FilmCraft/DaVinci são fechados (não há código para gerar); Buffer e R2 são SaaS com API. O hub tem Kdenlive e Shotcut, mas o fluxo usa Remotion/FilmCraft | **Não serve** |
| **BizManager** (Express/Prisma/PostgreSQL) | `prisma`, `psql`, `npm` e a API própria já são CLI. Gerar CLI do próprio backend duplicaria a API | **Não serve** |
| **ERP Dias do Canto** (Laravel, VPS) | `artisan`, `composer`, `ssh` e `docker` já fazem isso. Qualquer CLI que mexa no sistema do cliente precisa de revisão de segurança que não compensa | **Não serve** |
| **Prospecção comercial** (Instagram, e-mail) | Instagram é SaaS fechado sem CLI no hub; o hub tem Mailchimp, que só serve se a prospecção usar essa ferramenta [INCERTO]. Instagram/Buffer: use API oficial ou browser | **Não serve** |
| **AsyncHub CRM** | Seria só uma casca sobre a API do próprio produto; para expor ao agente é melhor um MCP ou skill escritos à mão | **Talvez**, só como padrão (a ideia de CLI com `--json` + `SKILL.md`), não a ferramenta |
| **tool-vault (Obsidian)** | O hub tem `obsidian` (via Local REST API) e `obsidian-cli`. O vault é pasta de Markdown que os agentes leem e escrevem direto, com `atualizar.sh` | **Não serve** (redundante) |

**Reaproveitável sem adotar:** o *padrão* (CLI com `--json`, `SKILL.md` gerado e uma regra de "chamar o software real, não reimplementar") serve de modelo para as skills do vault. Não precisa instalar nada para isso.

## Riscos e custos

- **Execução de código gerado:** a CLI roda comandos, scripts e subprocessos no seu computador com as suas permissões. O `SECURITY.md` do próprio projeto descreve o modelo de ameaça: um agente com injeção de prompt pode passar argumentos criados para ffmpeg, GIMP, LibreOffice. Há mitigações (listas de codecs permitidos, escape, `0o600` em credenciais), mas dependem de cada harness.
- **Supply chain do hub:** dos 79 itens do catálogo principal, **66 instalam com `pip install git+https://github.com/HKUDS/CLI-Anything.git#subdirectory=...` sem fixar commit** (pega o estado atual da branch principal); os outros 13 têm origens e métodos diferentes (PyPI, repositórios git de terceiros, `npm link`, `cargo install` com tag), e o registro é atualizado por PR de comunidade ("the hub updates instantly"). Das 24 públicas, 11 instalam por npm, 6 por pip, 2 por Homebrew, 1 por Go, 1 por uv, 1 por script `curl | bash` e 2 marcadas `bundled`, que se instalam fora do hub (a CLI do Obsidian vem com o aplicativo; a Android CLI tem instalador próprio do Google). O meta-skill ainda deixa o **agente descobrir e instalar** CLIs sozinho, o que é exatamente o padrão que o vault proíbe em [[find-skills]]. Regra: só o humano instala, lendo o código antes.
- **Custo em tokens:** o ciclo de 7 fases, testes reais e `/refine` roda uma sessão inteira de modelo de fronteira por software. [INCERTO] sem número publicado (o roadmap lista o benchmark como pendente).
- **Manutenção:** a CLI acompanha uma versão do software; quando o software muda, a CLI gerada quebra e precisa ser regerada. As próprias notícias do README mostram correções de compatibilidade (Kdenlive, GIMP, LibreOffice no macOS).
- **Licença:** Apache-2.0 para o projeto; as CLIs de terceiros têm licença própria [INCERTO, não li uma por uma].
- **Idioma e contexto:** parte da comunidade/issues é em chinês; sem problema para o código.

## Como usar (se um dia houver gatilho)

1. Instalar só depois de ler o código; em máquina ou container isolado, sem credenciais reais.
2. Preferir a CLI do hub **fixada num commit** (copiar `subdirectory` e instalar do commit exato) a rodar o meta-skill que auto-instala.
3. Dar ao agente só o diretório de trabalho necessário e conta ou chave de teste.
4. Rodar os testes da CLI e conferir o output de um caso real antes de confiar.

**Primeiro teste pequeno que valeria:** **nenhum agora.** Se aparecer um software de código aberto só-GUI (por exemplo uma ferramenta de CAD, áudio ou escritório que o Murilo use repetidamente), o teste é: ler o `skills/cli-anything-<software>/SKILL.md` e o `*_backend.py` dessa CLI no GitHub (sem instalar), depois rodar uma tarefa de leitura (listar, exportar) num container com o app instalado. Esse teste não tem dor na Async hoje.

## Ver também

- [[categoria-ferramentas-de-agentes]] · [[craft-anything]] · [[playwright-mcp]] · [[agent-browser]] · [[find-skills]] · [[conectores]] · [[catalogo-do-radar]]

## Fontes

- [github.com/HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything): README, `cli-anything-plugin/HARNESS.md`, `SECURITY.md`, `registry.json`, `public_registry.json`, issues (lidos em 2026-11-20)
- [arxiv.org/abs/2606.03854](https://arxiv.org/abs/2606.03854): resumo (lido em 2026-11-20; não li o artigo inteiro)
- [github.com/HKUDS](https://github.com/HKUDS): organização Data Intelligence Lab@HKU (`gh api orgs/HKUDS`)
