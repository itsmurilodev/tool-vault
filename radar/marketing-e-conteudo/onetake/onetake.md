---
titulo: "OneTake — skill de filme de produto em plano-sequência, com verificador de continuidade"
resumo: "Skill para Claude Code que faz filmes de lançamento e demos de produto sem corte (cada cena nasce da anterior), com interface refeita em HTML e um 'oracle' que mede continuidade. Licença PolyForm Noncommercial; uso comercial só com o Pro, US$ 79 pagamento único. Avaliar para lançamento de produto da Async."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, skills]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: skill
quando_usar: "Lançamento de um produto da Async (Encaixe, AsyncHub, OpenBot) que peça um filme de produto curto em plano-sequência (interface que se transforma em outra), aprovado no briefing; como é uso comercial, comprar o Pro (US$ 79) antes de começar."
quando_nao_usar: "Qualquer vídeo da Async ou de cliente com a versão grátis (PolyForm Noncommercial proíbe uso comercial); vlog, POV e edição de gente real; vídeo em volume; redistribuir a skill dentro de um produto ou SaaS (o Pro não fala disso)."
pre_requisito: "Um lançamento de produto com briefing aprovado; licença Pro comprada em nome da empresa; Python com Playwright/Chromium, numpy, scipy, Pillow, matplotlib, Node e FFmpeg em ambiente isolado."
---

# OneTake

> **Radar: ⏳ avaliar.** A ideia (continuidade medida, interface refeita em HTML) é boa para filme de lançamento, mas a Async não tem lançamento marcado e a versão grátis não pode ser usada em nada comercial.

## O que é

`feitangyuan/onetake` (site onetakemotion.com), de "Patrick". Skill no formato `SKILL.md` para Claude Code (ou `~/.agents/skills`) que faz filmes de lançamento, teasers e demos de funcionalidade em **um plano contínuo**: a barra de prompt se abre na janela do app, a janela vira o celular, sem corte. A interface do produto é **refeita em HTML a partir de screenshots** para a câmera poder entrar nela. Antes de um humano ver, um **oracle** (`scripts/verify_promo.py`, `probe.py`) mede quadro a quadro o que está na tela, cada passagem entre cenas, cadência uniforme, falta de pausa, áudio estourado e movimento rápido sem desfoque.

Dados verificados em 2026-11-26: 4.506 estrelas, 323 forks, 3 contribuidores, criado em 2026-09-26, push em 2026-11-19, última release `v1.1.0-lite` (2026-10-08). GitHub mostra `NOASSERTION`.

**Licença (lida em `LICENSE`):** **PolyForm Noncommercial 1.0.0**, com o aviso "onetake is free for noncommercial use only". O README: "Commercial use is not permitted." **Pro (onetakemotion.com, lido em 2026-11-26): US$ 79, pagamento único**, com licença comercial e o código-fonte de cada filme de exemplo; os filmes feitos com o Pro são seus (anúncios, lançamentos, trabalho pago para cliente, sem atribuição); licença pessoal cobre trabalho para qualquer cliente; comprada por empresa, deve sair no nome dela e vale para a equipe; inclui todas as versões 1.x; reembolso só em caso de falha técnica, cobrança duplicada ou download não entregue. Redistribuição dentro de SaaS e número de assentos: **a página não fala** ([INCERTO]; há páginas de licença Pro e de termos que não li).

Também é **outro pipeline de render**: Python + Playwright/Chromium, desfoque de movimento, 4K60, som; narração usa faster-whisper e Kokoro.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Ferramentas audiovisuais com IA") | Confere? | Valor verificado |
| --- | --- | --- |
| Licença PolyForm Noncommercial | Confere | `LICENSE`. |
| Pro US$ 79, pagamento único, para uso comercial | Confere | README e onetakemotion.com. O Pro também inclui o código-fonte dos filmes de exemplo e as atualizações 1.x. |
| "Não presumir que a licença autoriza redistribuir dentro de um SaaS" | Confere | A página do Pro não menciona redistribuição. |
| Versão grátis inadequada para vídeo promocional de empresa ou de cliente | Confere | PolyForm Noncommercial; o README diz para usar o Pro para cliente ou empresa. |
| Biblioteca de movimentos, UI refeita em HTML, desfoque de movimento, som, oracle de continuidade | Confere | README (seções do método, `scripts/`, `references/`). |
| Dependências Python, Playwright/Chromium, NumPy, SciPy, Pillow, Matplotlib, Node, FFmpeg | Confere | README; mais `opencv-python` para analisar referência e faster-whisper + Kokoro para narração. |
| Instalação `git clone ... ~/.claude/skills/onetake` | Confere | README. |
| API HTTP, SDK e MCP não confirmados | Confere | Não existem no repositório. |
| "Base de manutenção menor" | Confere | 3 contribuidores; última release em outubro. |
| Veredito "testar em projeto pessoal não comercial" | Não se aplica | Os vídeos do Murilo são das redes dele e da Async; o próprio plano do 05-Editor marca "uso comercial [INCERTO]". Na dúvida, tratar como comercial. |

## Quando usar

- Filme de lançamento de produto da Async, com briefing aprovado e licença Pro comprada em nome da empresa.
- Como inspiração de QA: a ideia do oracle (medir continuidade e cadência antes de mostrar) serve para qualquer pipeline, inclusive o Remotion.

## Quando não usar

- Com a versão grátis em qualquer coisa ligada a negócio.
- Para o conteúdo de rotina do 05-Editor.
- Quando HyperFrames ou Remotion com transições bem feitas resolvem (o relatório lembra que HyperFrames + GSAP podem dispensar o OneTake em movimentos contínuos simples).

## Como usar

1. Ter o lançamento e o briefing aprovados.
2. Comprar o Pro (US$ 79) e guardar o comprovante com o nome da empresa.
3. Instalar numa cópia isolada, com dependências Python num venv; conferir a interface refeita contra o produto real antes de publicar.

## Riscos e custos

- **Licença:** grátis só não comercial; Pro sem cláusula clara de SaaS.
- **Mais um pipeline de render** e um conjunto de dependências Python.
- Manutenção de 3 pessoas; métricas do autor não são validação independente.
- Interface refeita em HTML pode divergir do produto real.

## Ver também

- [[lemo-opuscar]] · [[hyperframes]] · [[remotion]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/feitangyuan/onetake](https://github.com/feitangyuan/onetake): `gh api` (estrelas, release, contribuidores), `LICENSE` e README (lidos em 2026-11-26)
- [onetakemotion.com](https://onetakemotion.com): preço e condições do Pro (lido em 2026-11-26)
- `05-Editor/historico/PLANO.md`: veredito original e "uso comercial [INCERTO]" (lido em 2026-11-26)
- Relatório "Ferramentas audiovisuais com IA" de 2026-11-26, seção 02 (consolidação sem teste)
