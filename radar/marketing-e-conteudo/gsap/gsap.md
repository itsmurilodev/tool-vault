---
titulo: "GSAP — biblioteca de animação JavaScript (da Webflow), grátis inclusive para uso comercial"
resumo: "Biblioteca de animação para HTML, CSS, SVG e valores, com timelines e plugins (SplitText, MorphSVG). É da Webflow desde 2024 e grátis desde 2025, mas com licença própria que proíbe usar em construtor visual concorrente do Webflow. Não é motor de vídeo: no 05-Editor só entraria junto com o HyperFrames. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, animacao, frontend]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Composição HyperFrames (se o HyperFrames entrar em teste num avulso), em que o GSAP é o adaptador de animação padrão; ou animação de página no site institucional que CSS, Web Animations API ou a lib de animação já usada no projeto não resolvem (timeline encadeada, SVG morph, texto quebrado por letra)."
quando_nao_usar: "No Remotion (o Fluxo 1 anima por quadro com interpolate/spring; GSAP é outro modelo de tempo); movimento simples que CSS resolve; dentro de qualquer produto da Async que ofereça ao usuário um construtor visual de animação sem código (é o uso proibido pela licença)."
pre_requisito: "Um projeto web ou uma composição HyperFrames concreta com animação que o CSS não resolve."
---

# GSAP

> **Radar: ⏳ avaliar.** Boa biblioteca, grátis e madura, mas hoje não há onde ela entre: o motor do 05-Editor é o Remotion, que não usa GSAP, e o site não tem animação que o CSS não faça.

## O que é

**GSAP (GreenSock Animation Platform)**, repositório `greensock/GSAP`: biblioteca JavaScript para animar propriedades CSS, SVG, canvas e valores numéricos, com timelines, easing e plugins (SplitText, ScrambleText, MorphSVG, DrawSVG, MotionPath, Flip, ScrollTrigger). **Não é renderizador de vídeo**: no vídeo, quem transforma a animação em MP4 é o motor (HyperFrames, por exemplo, controla a timeline do GSAP quadro a quadro em Chrome headless).

Dados verificados em 2026-11-26:

- `greensock/GSAP`: 31.301 estrelas, 2.472 forks, 3 contribuidores no GitHub, push em 2026-11-04, tag mais recente 3.15.1. O repositório é a distribuição; o desenvolvimento não é aberto a contribuição externa no modelo usual.
- npm `gsap` 3.15.1, campo `license`: "Standard 'no charge' license" (não é licença OSI; o GitHub não reconhece licença e o repositório não tem arquivo `LICENSE`).
- **Dono:** a Webflow comprou a GreenSock em outubro de 2024 e, no fim de abril de 2025, tornou o GSAP 100% grátis, inclusive os plugins antes pagos do Club GSAP (blog e página de atualizações da Webflow).
- Skills oficiais: `greensock/gsap-skills`, MIT, 19.104 estrelas, 4 contribuidores, push em 2026-07-29; skills `gsap-core`, `gsap-timeline`, `gsap-plugins`, `gsap-scrolltrigger`, `gsap-react`, `gsap-frameworks`, `gsap-performance`, `gsap-utils`.

**Licença (gsap.com/standard-license, lida em 2026-11-26):** uso comercial liberado, sem custo, inclusive plugins. **Proibido** sem autorização escrita: usar o GSAP em ferramenta que permita ao usuário criar animações visualmente, sem código, e que concorra com o construtor de animação do Webflow; fazer engenharia reversa para criar produto concorrente; remover avisos de propriedade. Código de animação gerado por IA **não** é uso proibido (FAQ). A Webflow pode alterar a licença (continuar usando vale como aceite) e encerrar o acesso de quem descumprir, com obrigação de apagar as cópias.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Video as Code") | Confere? | Valor verificado |
| --- | --- | --- |
| Biblioteca JS de animação, não renderizador de vídeo | Confere | README e docs. |
| Grátis, inclusive plugins | Confere | Standard License e anúncio da Webflow (abril de 2025). |
| Licença própria, distinta da MIT das skills | Confere | npm `gsap`: "Standard 'no charge' license"; `gsap-skills`: MIT. |
| "Verificar restrições a editores visuais concorrentes" | Confere, e é concreto | Proíbe construtor visual sem código que concorra com o Webflow. A Webflow pode mudar os termos sozinha. |
| Instalar skills com `npx skills add https://github.com/greensock/gsap-skills` | Confere | README do `gsap-skills`; no Claude Code também `/plugin marketplace add greensock/gsap-skills`. |
| "Licença mudou após aquisição pela Webflow" (pedido do coordenador) | Confere | Antes: plugins Club pagos. Desde abril de 2025: tudo grátis, mas a licença é da Webflow e traz a cláusula anti-concorrente. |
| "Prioridade alta" e "começar com HyperFrames + GSAP" | Não confere com o vault | O motor adotado é o Remotion, que não usa GSAP. GSAP só tem papel se o HyperFrames entrar em teste. |

## Quando usar

- Num avulso feito em HyperFrames (se o [[hyperframes]] sair de `avaliar` para teste): é o adaptador de animação dos exemplos oficiais, e a skill `gsap-timeline` ajuda o agente a escrever timelines corretas.
- No site institucional (Next.js + Tailwind), só se aparecer animação encadeada ou de SVG que CSS e Web Animations API não resolvem.

## Quando não usar

- Dentro do Remotion: o Fluxo 1 anima por número de quadro (`interpolate`, `spring`). Misturar outro modelo de tempo complica o render determinístico sem ganho.
- Para fade, slide e hover: CSS ou Web Animations API, sem dependência.
- Em produto da Async que dê ao cliente um editor visual de animação sem código: é exatamente o uso proibido pela licença.

## Como usar

1. Confirmar o gatilho (HyperFrames em teste ou animação de site que o CSS não faz).
2. Instalar só o pacote público `gsap` (sem `.npmrc` ou token de Club), em versão fixa.
3. Para agentes, instalar só as skills necessárias de `greensock/gsap-skills` (por exemplo `gsap-timeline`), não o conjunto inteiro.

## Riscos e custos

- **Licença controlada por uma empresa:** a Webflow pode mudar os termos a qualquer momento e encerrar o acesso de quem descumprir. Para site e vídeo, risco baixo; para produto que embuta o GSAP, rever a licença antes.
- Não é open source no sentido OSI, embora o código esteja publicado.
- Bundle a mais no site: medir com a skill `performance-web` antes de adotar.

## Ver também

- [[hyperframes]] · [[motores-de-video-por-codigo]] · [[remotion]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/greensock/GSAP](https://github.com/greensock/GSAP): `gh api` (estrelas, tags, contribuidores, ausência de `LICENSE`) e npm `gsap` 3.15.1 (lidos em 2026-11-26)
- [gsap.com/standard-license](https://gsap.com/standard-license): termos e FAQ (lido em 2026-11-26)
- [Webflow: "Webflow makes GSAP 100% free"](https://webflow.com/blog/gsap-becomes-free) e [Webflow acquires GSAP](https://webflow.com/blog/webflow-acquires-gsap) (consultados por busca em 2026-11-26)
- [github.com/greensock/gsap-skills](https://github.com/greensock/gsap-skills): README e lista de skills (lidos em 2026-11-26)
- [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): README, GSAP como adaptador (lido em 2026-11-26)
- Relatório "Video as Code" de 2026-11-26, seção 02 (consolidação sem teste)
