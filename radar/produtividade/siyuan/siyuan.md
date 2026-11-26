---
titulo: "SiYuan — base de conhecimento local-first em blocos (alternativa ao Obsidian e ao Notion)"
resumo: "Notas em blocos com referência bidirecional, SQL, CLI, API e Docker, em AGPL-3.0; sync oficial e S3/WebDAV são pagos. Guarda os documentos em .sy (JSON), não em Markdown: redundante com este vault (Obsidian + Git). Evitar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, notas, conhecimento]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: produtividade
natureza: ferramenta
quando_usar: "Reavaliar só se o vault em Markdown + Git + Obsidian deixar de servir num ponto concreto que o SiYuan resolve (ex.: consulta SQL por bloco que os agentes precisem e a busca por nome/resumo não dê), e com um plano de exportação de volta para Markdown."
quando_nao_usar: "Como segundo lugar de notas ao lado deste vault; para conhecimento que os agentes leem pelo sistema de arquivos e pelo Git (o .sy é JSON); como sync entre dispositivos sem pagar o plano."
pre_requisito: "Decisão explícita de sair do Obsidian/Markdown e um teste de exportação completa de ida e volta."
---

# SiYuan

> **Radar: ⛔ evitar.** O produto é bom, mas o seu "segundo cérebro" já existe: este vault em Markdown, versionado no Git, aberto no Obsidian e lido direto pelos agentes. O SiYuan guarda os documentos em `.sy` (JSON), então trocar ou somar quebraria exatamente o que faz o vault funcionar com os agentes. Alternativa: continuar com este vault (Markdown + Git) no Obsidian.

## O que é

`siyuan-note/siyuan` (site b3log.org/siyuan). Gestão de conhecimento em blocos, com referência e *embed* de bloco, links bidirecionais, editor Markdown WYSIWYG, consultas SQL, bancos (*attribute views*), plugins e IA via API compatível com OpenAI. Dados da API do GitHub em 2026-11-26:

- Licença **AGPL-3.0**; criado em 2020-08-30; ~47,4 mil estrelas, ~3,1 mil forks; ~140 contribuidores (contagem da API, com anônimos); release `v3.8.12` em 2026-11-24.
- **Formato:** "cadernos comuns guardam documentos `.sy` como JSON" (README). Exporta para Markdown, HTML e Word, mas o dado vivo não é Markdown.
- **CLI** (`siyuan`, binário do kernel) com busca, SQL, exportação e `--dry-run` em comandos que alteram; **API HTTP** documentada em `docs/API.md`; **Docker** (só navegador, sem exportar PDF/HTML/Word e sem importar Markdown, segundo o README).
- **MCP:** não encontrei servidor MCP oficial no README nem na organização [INCERTO].
- Preços (b3log.org/siyuan/en/pricing.html, lido em 2026-11-26): **Free** local; **PRO** US$ 64 pagamento único (S3/WebDAV de terceiros); **Subscription** US$ 148 com sync e backup oficiais e 8 GB. A página chama o plano de "Lifetime" no cartão e de "annual subscription" no FAQ: confirmar antes de comprar [INCERTO].

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| AGPL-3.0; núcleo local grátis, sync e serviços pagos | Confere |
| API, plugins, Docker | Confere; há também CLI, que o relatório não cita |
| "Recursos MCP precisam ser confirmados" | Não há MCP oficial que eu tenha achado |
| "Markdown" | Edita em Markdown, mas **guarda em JSON (.sy)**: o ponto que o relatório não diz e que decide o veredito |
| "Sincronização móvel e Docker com limitações" | Confere (README: Docker só navegador; disco de sync de terceiros não suportado) |

## Quando usar

- Não há uso hoje. Reavaliar só nas condições de `quando_usar`.

## Quando não usar

- Ao lado deste vault ou do Notion: [[appflowy]] já está em avaliar justamente por ser "mais um lugar".
- Para o conhecimento que os agentes consultam: eles leem Markdown no disco e o histórico no Git; com `.sy`, precisariam de API ou CLI do SiYuan rodando.

## Riscos e custos

- **Aprisionamento de formato:** saída depende da exportação; teste ida e volta antes de qualquer migração.
- **Sync pago e frágil por fora:** o README avisa que disco de sync de terceiros pode corromper dados.
- **AGPL:** relevante só se modificar e oferecer como serviço.

## Ver também

- [[appflowy]] · [[como-usar-o-radar]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/siyuan-note/siyuan](https://github.com/siyuan-note/siyuan): README, LICENSE, API do GitHub, lidos em 2026-11-26
- [b3log.org/siyuan/en/pricing.html](https://b3log.org/siyuan/en/pricing.html), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção SiYuan
