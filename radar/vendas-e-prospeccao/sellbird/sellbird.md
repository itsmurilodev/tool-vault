---
titulo: "Sellbird (ex-Harvey) — prospecção B2B e cold email rodando no seu Claude Code ou Codex"
resumo: "Pipeline local em Python (AGPL-3.0) que acha empresas, lê os sites, encontra quem decide, verifica o e-mail, escreve e envia cold email e trata as respostas, pensando pela sua assinatura do Claude ou do ChatGPT. Bem construído, mas sem processo comercial validado na Async, sem regra de LGPD nem opt-out em português: avaliar, e só como gerador de lista sem envio."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/vendas-e-prospeccao, prospeccao, cold-email, lgpd, agentes]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: vendas-e-prospeccao
natureza: ferramenta
quando_usar: "Gatilho para TESTAR: ICP da Async escrito (setor, região, porte, quem decide), uma oferta que já fechou alguns negócios e a pesquisa manual de empresas medida como gargalo. O teste é em modo só lista (`sellbird discover` + sinais + `sellbird export`), com envio desligado, num segmento e numa região, comparando com a pesquisa manual na mesma amostra."
quando_nao_usar: "Para disparar cold email no Brasil sem avaliação de legítimo interesse (LIA) e sem domínio de envio separado; com autopilot ligado; ao lado do Apollo (escolha um gerador de lista); como 'produto' revendido a cliente sem passar pelo Jurídico Async (AGPL + CLA que permite versão fechada); quando a prospecção ainda é por indicação e rede pessoal."
pre_requisito: "ICP escrito e oferta validada (ver prospeccao-e-midia-paga); máquina ou VM isolada com Python 3.11+; assinatura Claude Pro/Max ou ChatGPT com Codex, com os termos de uso automatizado conferidos; para enviar (fase posterior): domínio de envio dedicado com SPF/DKIM/DMARC, aquecimento e verificador de e-mail."
---

# Sellbird

> **Radar: ⏳ avaliar.** É o projeto mais cuidadoso da categoria que já vi (aprovação humana por padrão, portão determinístico antes do envio, opt-out imediato, agente sem poder de aprovar), mas resolve uma etapa que a Async ainda não tem: um outbound repetível. Sem ICP escrito e oferta validada, multiplica zero. Quando o gatilho aparecer, testar só como gerador de lista.

## O que é

`ethanplusai/sellbird` (site sellbird.ai), antes chamado **Harvey** (renomeado na 0.4.0). Copyright de Voyage Studios LLC (d/b/a Sellbird) e contribuidores; a parte MIT antiga é de Ethan Rogers. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-03-12 (≈ 8 meses); **7.414 estrelas, 1.546 forks, 31 contribuidores, 578 commits** (444 do mantenedor principal), 98 issues + PRs abertos, push no mesmo dia. Release **v0.5.0 em 2026-11-25**. `pyproject.toml` marca "Development Status :: 4 - Beta".
- **Licença:** `AGPL-3.0-only` desde a 0.4.0; até a 0.3.x (Harvey) era MIT e esse código continua MIT (`NOTICE`). Há **CLA** (versão 1.0, 2026-11-24) que dá à Sellbird licença perpétua para usar contribuições "under any license terms Sellbird chooses, including proprietary, commercial and hosted" — e o README anuncia "Coming soon: a hosted version". Sinal de open-core: a versão hospedada pode ganhar recursos que o AGPL não terá.
- **Stack:** Python 3.11+, SQLite (`aiosqlite`), YAML, FastAPI + uvicorn (dashboard local em `127.0.0.1:5555` com token), Playwright, httpx, BeautifulSoup, `mcp`. Docker só documentado para Linux.
- **Como "pensa":** chama o **Claude Code CLI** da sua assinatura Pro/Max (ou o **Codex** de um plano ChatGPT), sem chave de API. A chamada roda isolada (`--safe-mode`, sem ferramentas, sem CLAUDE.md, sem MCP, pasta temporária vazia) e o Sellbird lê a cota e se limita (`max_daily_claude_percent: 80`). A decisão do que fazer em cada ciclo é determinística, não do modelo.
- **Pipeline:** achar empresas (OpenStreetMap grátis por padrão, ou fonte paga como DataForSEO) → ler o site da empresa atrás de sinais (sem modelo) → achar quem decide (até 2 pessoas por empresa, nas páginas da própria empresa) → descobrir o padrão de e-mail e verificar 1 endereço (Reoon, ZeroBounce, Hunter ou SMTP) → escrever a sequência → enviar por Gmail API, Microsoft 365 (Graph) ou SMTP, dentro do limite diário e do horário comercial do destinatário → ler respostas, tratar opt-out e passar a você o que não deve responder sozinho. Também: Instantly como sequenciador, Twilio (texto com consentimento), LinkedIn por automação de navegador (**desligado por padrão; o próprio projeto diz que viola os termos do LinkedIn**).
- **Dentro do agente (0.5):** `sellbird connect` adiciona um MCP local ao Claude Code, Claude desktop e Codex. O agente lê, rascunha e planeja; **aprovar, enviar, comprar e retomar o envio são cliques seus no app** (docs/agent-app.md e sellbird.ai/docs/mcp). Há também um MCP hospedado com OAuth, ligado à versão hospedada.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "Anteriormente Harvey", AGPL-3.0 | ✅ Sim. Detalhe que faltou: AGPL só desde a 0.4.0; até 0.3.x era MIT; CLA permite versão fechada. |
| Versão 0.5.0 de 25/11/2026; guia baseado na 0.4.0 | ✅ Tag v0.5.0, 2026-11-25. |
| ≈ 7,4 mil estrelas e 1,5 mil forks | ✅ 7.414 e 1.546. Contribuidores (31) e concentração no mantenedor (444 de 578 commits) não estavam no relatório. |
| Python 3.11+, SQLite, YAML, Docker, local | ✅ `pyproject.toml`; Docker documentado só para Linux. |
| CLI, dashboard, CSV, MCP; API REST pública estável não confirmada | ✅ Correto. O dashboard tem uma API JSON (FastAPI) **local e com token**, não uma API pública. |
| Provedores Claude Code/Codex; Gmail API, M365, SMTP | ✅ E também Instantly, Twilio e LinkedIn (opcional, desligado). |
| Sinais NO_SCHEMA_MARKUP, BLOG_STALE, BLOCKS_AI_CRAWLERS, TECH_STACK, SITE_PAGE_COUNT, RUNNING_GOOGLE_ADS/META_ADS, NO_ONLINE_BOOKING, INCUMBENT_AGENCY, FUNDING_ROUND | ✅ Todos existem em `sellbird/signals.py`. A doc fala em 29 sinais e o `how-it-works.md` em "23-signal catalog": a própria documentação não bate. |
| Problemas da 0.4.0 com português (cargos, /sobre, /contato, descadastro) | ⚠️ Parcial, pela inspeção do código em `main`: o handler tem regras de opt-out sem modelo para inglês, hebraico, espanhol, francês (e um PR para árabe), **nenhuma para português**; um "me tire da lista" em PT depende do modelo ler. Os outros itens (cargos, páginas) não reproduzi: [INCERTO]. |
| O Sellbird declara vínculo de afiliado com TrulyInbox | ✅ README: "TrulyInbox links in this project are affiliate links"; os links levam `?via=sellbird`. A recomendação de aquecimento vem com incentivo comercial. |
| Reoon "100 créditos iniciais + 20/dia" | ✅ Página do Reoon (2026-11-26): 100 créditos instantâneos no cadastro + 20 verificações/dia (até 600/mês). |
| Custo: código grátis + IA, dados, verificação, domínio, caixa, infra | ✅ README: Workspace "about $7 a month", DataForSEO "about $0.37 per 1,000". Em reais, o Workspace Business Starter está R$ 40,90/usuário/mês no anual (workspace.google.com/pricing, 2026-11-26). |
| "Alegações de 5× receita e 3× menos custo sem comprovação" | ✅ Concordo: não há benchmark independente. O README também compara com ferramentas "de US$ 250–500/mês" sem fonte. |
| Usar assinatura em aplicação comercial exige checar os termos | ✅ Correto e importante; o próprio Sellbird diz "Check the terms and usage limits of the provider you choose". **Não li os termos da Anthropic nem da OpenAI para este caso: [INCERTO].** |
| VPS de 2 vCPU/4 GB serve para piloto | [INCERTO] — estimativa do relatório, não requisito oficial. |

## LGPD e envio automatizado (o ponto que decide)

A regra da Async está em [[prospeccao-e-midia-paga]]: e-mail nominal (`nome@empresa.com`) e nome do sócio **são dado pessoal**; prospecção se apoia em **legítimo interesse**, que exige contato pertinente, origem defensável, oposição respeitada na hora e transparência sobre a origem.

O que o Sellbird já faz a favor disso:

- Rascunho espera aprovação por padrão; autopilot exige digitar `autopilot` no painel.
- Portão sem modelo antes do envio (merge tag vazia, frases proibidas, links demais, endereço não entregável, divergência com o banco), `do_not_contact` checado na hora do envio, kill switch por taxa de bounce, `sellbird sending pause`.
- Opt-out imediato e permanente, com o motivo registrado ("Why?") e linha de opt-out obrigatória no rodapé.
- Coleta de pessoas só nas páginas da própria empresa (origem rastreável), no máximo 2 por empresa.

O que **não** cobre para o Brasil:

- A doc jurídica (`docs/deliverability.md`) trata de CAN-SPAM, GDPR/PECR, CASL; **não menciona LGPD**. O checador por destinatário (Precleared) atende 14 países e **o Brasil não está entre eles** (lista no `CLAUDE.md` do repositório).
- Sem regra de opt-out em português (ver tabela acima).
- O rodapé obrigatório é o endereço postal do CAN-SPAM; a LGPD pede outra coisa: dizer de onde veio o dado e como se opor. Isso precisa ser escrito por vocês no template.
- O Scout busca empresas em DuckDuckGo → Bing → Google (segundo o `CLAUDE.md` do repo) — raspagem de buscador tem termos próprios: [INCERTO] para cada um.

Conclusão: antes de qualquer envio, uma avaliação de legítimo interesse escrita (finalidade, necessidade, origem, como se opõe) e o domínio de envio separado. Na fase de teste, **não enviar**.

## Quando usar

- Depois do gatilho do frontmatter: um segmento e uma região (o relatório sugere oficinas, climatização, clínicas odontológicas ou prestadores residenciais em Sapucaia do Sul, Esteio, São Leopoldo e Canoas — escolha **um**), em modo só lista, medindo precisão dos sinais (sinais confirmados ÷ avaliados) e custo por empresa qualificada contra a pesquisa manual na mesma amostra.
- Como referência de arquitetura para o orquestrador próprio: decisão determinística do ciclo, modelo isolado sem ferramentas, orçamento de cota, portão sem modelo antes de ação externa, agente com chave limitada que não aprova nada. Ler o código não depende de gatilho.

## Quando não usar

- Para enviar cold email agora: não há ICP escrito, oferta validada nem LIA.
- Junto com o Apollo: os dois geram lista; o caminho da nota [[prospeccao-e-midia-paga]] começa pelo Apollo free tier. Se o público for pequeno negócio local (onde o README diz que bases como Apollo cobrem pouco), o Sellbird com OpenStreetMap pode ser a escolha — mas é um ou outro.
- Revender o Sellbird (ou um fork) como serviço a clientes: AGPL obriga a oferecer o código modificado a quem usa pela rede; com o CLA e a versão hospedada a caminho, o rumo do projeto pode mudar. Passar pelo Jurídico Async.

## Como usar

1. Não instalar agora. Quando houver gatilho, numa **VM ou usuário isolado**, nunca na máquina com as chaves dos projetos.
2. **Não usar o atalho "deixe o Claude instalar"** (`claude` dentro do repo + "set up Sellbird for me"): o `CLAUDE.md` do repositório instrui o agente a rodar `pip install -e .`, `playwright install chromium` e, para Codex, `npm install -g @openai/codex@<versão>`. Instalar à mão, lendo cada passo. O mesmo `CLAUDE.md` tem frases desatualizadas ("the only paid integration is Instantly") que não batem com o README.
3. Fixar a versão (tag `v0.5.0`), configurar `channels.email.require_approval: true` (padrão) e não configurar caixa de envio no teste.
4. `sellbird train <site>`, confirmar sinais, `sellbird discover`, `sellbird export`; revisar a amostra à mão e registrar falsos positivos.

## Riscos e custos

- **Dependências pagas reais:** assinatura Claude Pro/Max ou ChatGPT (a cota é dividida com o seu trabalho), caixa de envio (Workspace ou M365), domínio de envio, aquecimento (TrulyInbox recomendado com link de afiliado; API só a partir do plano Starter, US$ 22/mês no anual), verificador (Reoon free tier), e opcionalmente DataForSEO e Hunter. Ver [[ecossistema-de-prospeccao]].
- **Termos do provedor de IA:** usar a assinatura de consumo para um robô comercial 24/7 pode não ser o uso previsto: [INCERTO], conferir antes.
- **Maturidade e governança:** 8 meses, beta, uma pessoa concentra a maior parte dos commits, CLA que permite fechar o código.
- **Reputação de domínio:** cold email do domínio principal queima o domínio (o próprio projeto avisa). Nunca misturar com o domínio do Resend, que é o e-mail transacional adotado em [[email-transacional]].
- **Injeção de prompt:** o Sellbird lê sites e respostas de terceiros; ele mesmo segura no autopilot e-mails que citam as próprias instruções. Manter aprovação manual.

## Ver também

- [[ecossistema-de-prospeccao]] · [[twenty-crm]] · [[n8n]] · [[prospeccao-e-midia-paga]] · [[adocao-de-ferramenta]]
- [[categoria-vendas-e-prospeccao]] · [[catalogo-do-radar]]

## Fontes

- [github.com/ethanplusai/sellbird](https://github.com/ethanplusai/sellbird): README, `LICENSE`, `NOTICE`, `CLA.md`, `pyproject.toml`, `CLAUDE.md`, `docs/deliverability.md`, `docs/how-it-works.md`, `docs/approval-and-sending.md`, `docs/roadmap.md`, `sellbird/signals.py`, `sellbird/agents/handler.py`, release v0.5.0, contribuidores e commits via `gh api` (lidos em 2026-11-26)
- [sellbird.ai/docs/mcp](https://sellbird.ai/docs/mcp/): MCP local e hospedado, o que o agente pode e não pode fazer (2026-11-26)
- [Reoon — preços](https://www.reoon.com/email-verifier/) e [TrulyInbox — preços](https://www.trulyinbox.com/pricing/) (2026-11-26)
- [Google Workspace — preços](https://workspace.google.com/pricing) (2026-11-26)
- Relatório "Sellbird e o ecossistema de prospecção com IA" (2026-11-26), trazido pelo Murilo: dado, não fonte primária
