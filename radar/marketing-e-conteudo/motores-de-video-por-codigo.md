---
titulo: "Motores de vídeo por código — Remotion, HyperFrames, raea, GSAP e quem faz o quê"
resumo: "Separa motor de render (Remotion, HyperFrames, raea), biblioteca de animação (GSAP e afins) e camada criativa (Lemo-Opuscar, OneTake, skills de explicativo). Decisão vigente: um motor só, o Remotion, no Fluxo 1 do 05-Editor; os demais ficam em avaliar ou evitar. Registra onde os relatórios de 2026-11-26 contradizem essa decisão."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, comparacao]
status: ativo
atualizado: 2026-11-26
---

# Motores de vídeo por código

## 📌 Resumo

Três camadas que os relatórios costumam misturar:

1. **Motor de render:** transforma a composição em MP4 quadro a quadro. [[remotion]] (React), [[hyperframes]] (HTML), [[raea]] (React na GPU, Rust + Bevy). **Escolha um.**
2. **Biblioteca de animação:** move coisas dentro da composição, não gera vídeo. [[gsap]], Motion, Anime.js, Lottie, CSS/Web Animations API. Depende do motor: o Remotion anima por número de quadro (`interpolate`, `spring`); o HyperFrames usa GSAP como adaptador padrão.
3. **Camada criativa:** estilo, roteiro e método em cima de um motor. [[lemo-opuscar]], [[onetake]], [[vox-style-video-skill]], [[gbro-collage-broll]], [[claude-animation-base]]. **Atenção:** Lemo-Opuscar, OneTake e Claude Animation Base trazem **render próprio** (navegador headless + FFmpeg); usá-los é, na prática, somar mais um motor.

> 💡 **Analogia:** o motor é a câmera e a ilha de edição; a biblioteca de animação é o operador de efeito; a camada criativa é o diretor de arte. Dá para trocar de diretor de arte sem trocar a câmera, mas não dá para filmar com três câmeras incompatíveis e montar um filme só.

## ✅ Decisão vigente

- **Motor: Remotion**, em uso real no Fluxo 1 do 05-Editor (presets `estilo.tsx`, composição `Lote.tsx`, versão 4.0.542). O HyperFrames era o motor previsto no plano original e foi trocado na prática (`05-Editor/historico/PLANO.md`).
- **Formatos atuais** (POV, vlog de rotina, texto sobre clipe) são imagem real, corte seco e pouca tipografia. Nenhum pede motion graphics. Por isso todo o resto fica em `avaliar` ou `evitar`.
- **Regra:** um motor em produção. Um segundo motor só entra substituindo o primeiro, depois de teste em cópia do projeto com ganho medido.

```mermaid
flowchart TD
    A["Vídeo novo"] --> B{"Formato de rotina<br/>(POV, vlog, texto sobre clipe)?"}
    B -- "sim" --> R["Remotion (Fluxo 1)<br/>ou FilmCraft (Fluxo 2)"]
    B -- "não: avulso aprovado" --> C{"Precisa de motion graphics<br/>que o Remotion não faz bem?"}
    C -- "não" --> R
    C -- "sim" --> D["Propor TESTE de um motor<br/>(HyperFrames ou raea), em cópia,<br/>com motivo no briefing"]
    D --> E["Estilo e método: Lemo-Opuscar,<br/>OneTake (Pro), skill de explicativo<br/>só depois do motor decidido"]
```

## 📋 Quem faz o quê

| Item | Camada | Radar | Papel e limite | Ficha |
| --- | --- | --- | --- | --- |
| Remotion | Motor (React, Chrome headless + FFmpeg) | ✅ adotar | Motor do Fluxo 1; grátis até 3 pessoas, depois Creators US$ 25/usuário/mês ou Automators US$ 0,01/render (mín. US$ 100/mês) | [[remotion]] |
| HyperFrames | Motor (HTML, Chrome headless + FFmpeg) | ⏳ avaliar | Apache-2.0, grátis; concorre com o Remotion; plugin instalado (0.9.28) e parado | [[hyperframes]] |
| raea | Motor (React na GPU, Rust + Bevy) | ⏳ avaliar | Licença FSL, releases diárias; só se o render do Remotion virar gargalo medido | [[raea]] |
| GSAP | Biblioteca de animação | ⏳ avaliar | Grátis da Webflow, com cláusula anti-concorrente; só tem papel se o HyperFrames entrar | [[gsap]] |
| Lemo-Opuscar | Criativa + render próprio | ⏳ avaliar | 99 estilos; guias CC BY-NC com permissão para filmes próprios e de cliente; plugin instalado e nunca usado | [[lemo-opuscar]] |
| OneTake | Criativa + render próprio | ⏳ avaliar | Filme de produto em plano-sequência; grátis só não comercial, Pro US$ 79 | [[onetake]] |
| Vox-Style Video Skill (explainer-shorts) | Skill sobre HyperFrames | ⏳ avaliar | Explicativo estilo colagem; ZIP no Gumroad, MIT | [[vox-style-video-skill]] |
| gbro-collage-broll | Skill de geração (Codex + Gemini) | ⛔ evitar | Parada desde julho; modelo padrão desligado | [[gbro-collage-broll]] |
| Claude Animation Base | Kit de personagem + render próprio | ⏳ avaliar | p5.brush; o Clawd é da Anthropic | [[claude-animation-base]] |

## 🔁 Alternativas citadas de passagem (sem ficha)

| Alternativa | Veredito em uma linha |
| --- | --- |
| Motion Canvas (MIT, 20,3 mil estrelas, push em 2026-07-02) | ⏳ avaliar: animação técnica com áudio sincronizado; seria um quarto motor, sem dor. |
| Manim Community (MIT, 42,9 mil estrelas) | ⏳ avaliar: só para vídeo de matemática; não há formato desse tipo. |
| `vox-explainer` (heygen-com/hyperframes-community-skills, Apache-2.0) | ⏳ avaliar: alternativa oficial e auditável à [[vox-style-video-skill]]; escolher uma das duas se o HyperFrames entrar. |
| `gbro-collage-info` (pyang5166, MIT, 58 estrelas) | ⏳ avaliar: colagem informativa em HyperFrames sem modelo de imagem; fixa `hyperframes@0.7.56` e está parada desde 2026-08-01. |
| Motion (motion.dev, MIT) / Anime.js / CSS e Web Animations API | Para o site institucional, preferir CSS/WAAPI; lib só com animação que o CSS não faz. |
| Lottie (airbnb/lottie-web, MIT, push em 2025-09) | ⏳ avaliar: animação leve pré-definida em app; não é vídeo. |
| Rive | ⏳ avaliar: mascote interativo dentro de app; preferir ao [[claude-animation-base]] nesse caso. |
| MoviePy | ⛔ evitar no 05-Editor: o Fluxo 1 já faz corte com FFmpeg e composição com Remotion. |
| After Effects / DaVinci Resolve | Edição manual; fora do escopo de vídeo por código (o Fluxo 2 usa FilmCraft). |
| Claude Motion (beta em Team/Enterprise, segundo o relatório) | [INCERTO]: não verificado; sem render local, não substitui o motor. |
| Claude Video Studio (projeto comunitário) | [INCERTO]: o próprio relatório diz que não foi auditado; não verificado. |

## ⚠️ Onde os relatórios de 2026-11-26 contradizem o vault

| Relatório | Recomendação | Situação no vault |
| --- | --- | --- |
| Relatório HyperFrames e agentes | "HyperFrames é o primeiro piloto; Remotion é referência" | **Contradiz.** Remotion já é o motor adotado. |
| Video as Code | "Começar com HyperFrames, GSAP, FFmpeg… só depois comparar Remotion" | **Contradiz.** Mesma razão; GSAP só faria sentido com HyperFrames. |
| Ferramentas audiovisuais com IA | HyperFrames "adotar como fundação" (nota 9,5/10); Lemo-Opuscar prioridade alta | **Contradiz.** HyperFrames em avaliar; Lemo sem uso real. As notas 0–10 do relatório não são medição. |
| Pesquisa tecnológica — 8 ferramentas (2.4) | raea prioridade ALTA, piloto contra o Remotion | **Contradiz.** O gatilho do raea (render do Remotion como gargalo medido) não existe. |
| Edição de vídeo com IA | "Começar com Remotion, testar HyperFrames em paralelo, escolher um motor" | **Confere** na escolha do motor. O "testar HyperFrames em paralelo" só vale com um avulso que peça motion graphics. |

Todos os relatórios concordam com o ponto central do vault: **não manter dois motores em produção**. A divergência é só sobre qual começa, e eles partem do zero, sem saber que o Remotion já roda o Fluxo 1. Também miram demos de SaaS, catálogo e explicativos, que não são os formatos do canal hoje.

## 🔗 Relacionados

- [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]] · [[como-usar-o-radar]]

## Fontes

- Fichas ligadas acima, com as fontes primárias de cada item (lidas em 2026-11-26)
- `05-Editor/historico/PLANO.md`, `05-Editor/README.md` e `05-Editor/remotion/package.json` (lidos em 2026-11-26)
- `gh api` de motion-canvas/motion-canvas, ManimCommunity/manim, airbnb/lottie-web, motiondivision/motion e heygen-com/hyperframes-community-skills (2026-11-26)
- Relatórios de 2026-11-26: "Relatório HyperFrames e agentes", "Video as Code", "Ferramentas audiovisuais com IA", "Edição de vídeo com IA", "8 ferramentas" (consolidação sem teste)
