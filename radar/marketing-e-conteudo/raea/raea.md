---
titulo: "raea (Render Anything Engine) — vídeo, motion e 3D em React, renderizado na GPU local"
resumo: "Motor em Rust + Bevy com API parecida com a do Remotion, licença FSL (não é open source), com 5 semanas de vida e releases diárias. Interessante, mas sem dor que o justifique hoje: o Remotion já é o motor do 05-Editor. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho para TESTAR: o render do Remotion virar gargalo medido no Fluxo 1 (lotes grandes demorando), ou surgir um avulso com 3D/motion pesado que o Remotion não resolve; o teste é em cópia do 05-Editor e com versão fixa. Critério para ADOTAR (separado): semanas sem RC, ganho medido no Lote real e aparência equivalente quadro a quadro."
quando_nao_usar: "Como segundo motor ao lado do Remotion; como substituto do Remotion no Fluxo 1 hoje (exige portar estilo.tsx e Lote.tsx, e o projeto tem 5 semanas); para oferecer o próprio raea (ou um produto que o substitua) como serviço a terceiros, o que a licença FSL restringe."
pre_requisito: "Mac Apple Silicon (ou Linux/Windows com GPU DirectX 12/Vulkan), uma dor de render medida no Remotion e uma cópia do projeto 05-Editor para testar sem tocar na produção."
---

# raea

> **Radar: ⏳ avaliar.** Promissor e, no motor via CLI, com boa postura de privacidade (o app Free envia estatísticas obrigatórias), mas jovem demais e redundante com o Remotion; só entra se o render do Remotion virar dor medida ou surgir um avulso com 3D/motion pesado.

## O que é

`shinyobjectz/raea` (site raea.io), do Shane Murphy. Motor de render em Rust + Bevy: composições escritas em React/TypeScript, renderizadas na GPU local (macOS Apple Silicon, Linux x86_64, Windows). Faz vídeo, motion graphics, 3D e jogos. Há também um app desktop (chat, timeline, review). Dados verificados via `gh api` em 2026-11-20:

- Criado em 2026-10-18; ~2,8 mil estrelas, 206 forks, 8 contribuidores, 17 issues e 2 PRs abertos, push no mesmo dia.
- Release estável v0.1.8 em 2026-11-20, depois de ~10 RCs só nesta semana. O README ainda diz "0.1.6 é a última" e "uma release por dia desde 0.1.1": instável por construção.
- **Licença (lida em `LICENSE`):** FSL-1.1-ALv2 (Functional Source License). Pode usar, copiar e alterar para qualquer fim, **exceto "Competing Use"**: disponibilizar o raea a terceiros numa oferta comercial que o substitua, substitua outro produto da raea que o use, ou ofereça funcionalidade substancialmente parecida. Uso interno é expressamente permitido. Cada versão vira Apache-2.0 dois anos depois. O GitHub mostra `NOASSERTION`. **Não é open source** no sentido da OSI, apesar do "open source, free for everyone" do tweet do autor. Cobrar pela edição e entregar o vídeo pronto é outro caso (a licença restringe oferecer o *software*, não o resultado); não é parecer jurídico, e quem usar o raea dentro de um produto da Async deve passar pelo Jurídico Async.
- Motor e app grátis. Só o motor (CLI) dispensa conta: no Mac, o primeiro acesso ao app pede login e vínculo da máquina, inclusive no Free (raea.io/docs/tutorials/get-started). Pro (nuvem, busca, publicação) e Team são pagos. Preços em raea.io/pricing, consultados em 2026-11-20: motor, app e render local grátis; Pro US$ 15/mês e Team US$ 99/mês por equipe, ambos **preços de lançamento** (previstos US$ 25 e US$ 149; quem mantém a assinatura de lançamento conserva o preço).

**Afirmações do autor × o que foi verificado**

- "Sem navegador": confirmado na arquitetura (JavaScriptCore no macOS, QuickJS nos outros; nenhum Chrome).
- "Mais rápido que HyperFrames e Remotion": **sem benchmark independente contra o Remotion.** Os benchmarks de terceiros não se contradizem; medem coisas diferentes (do pessoal do `kumanday/media-tooling`, `docs/RAEA.md`, e do PR #3 do raea, num M3 Max):
  - Mesma peça de 78 s, 1080×1920, escrita em React (canary antigo 0.1.0-canary.2): raea 36,0 s (22,5 s com `--lite`) × HyperFrames 49,7 s de relógio. Os "140 s" do HyperFrames são tempo de CPU (37 s no raea).
  - Os "108 s × 50 s" são do **build corrigido do PR #3** (já incorporado à tag v0.1.8), no modo HTML do raea (renderizar páginas feitas para o HyperFrames): mais lento que o próprio HyperFrames. A canary.2 publicada falhava antes do primeiro quadro HTML.
  - Três imagens avulsas (stills): raea 17,8 s × HyperFrames 4,7 s; com `raea --lite`, 3,7 s.
- Páginas HyperFrames (HTML) no raea: o PR #3 (`window.__timelines` e o bundler) está fechado e foi incorporado à tag v0.1.8 (informação do Revisor, não reconferida por mim na tag). No teste do próprio PR, SSIM médio 0,993 contra o render original, com 108 s contra 50 s. Não rodei: [INCERTO] fora dos números do PR.

## Quando usar

- Se o render do Fluxo 1 virar gargalo medido (tempo por lote) e o raea, num teste em cópia, render o mesmo `Lote` mais rápido com a mesma aparência.
- Avulso com 3D ou motion pesado que o Remotion não faz bem.
- Sem adotar o motor: `raea check` (clipping de texto, contraste, áreas seguras, freezes, loudness) e `raea cut` (corte pela fala) são ideias úteis. Em arquivo isolado, o `check` mede loudness, true peak, som que para de repente, trechos congelados e manchas em áreas escuras (`docs/manual/reference/cli/check.md`, v0.1.8); só os testes de **texto** (cortado, sob botões da plataforma, legenda curta, contraste) exigem o manifesto do render do próprio raea. Não há um equivalente do `hyperframes measure` (cortes e sincronia boca × voz) que sirva isolado.

## Quando não usar

- Hoje, no Fluxo 1: o motor está em `adotar` e funciona. Trocar não resolve dor nenhuma conhecida.
- Ao lado do Remotion (dois motores duplicam presets e tipografia; mesma razão do HyperFrames estar em avaliar).
- Overlay com transparência: **resolvido na v0.1.8.** `raea render --alpha` exporta PNG ou MOV com alpha, e no Mac o padrão é ProRes 4444 (`--alpha-codec prores|hevc|rle|png`; `.mp4` não guarda alpha), lido por DaVinci, Premiere e CapCut (`docs/manual/reference/cli/render.md`, tag v0.1.8). O "sem alpha" era do canary.2 (relato do media-tooling). Qualidade do alpha em composição real: sem teste meu.
- Dependendo de fonte do Google: raea não baixa Google Fonts em composição React; é preciso incluir os arquivos de fonte em `media/fonts/` com `@font-face` (o 05-Editor hoje usa `@remotion/google-fonts` para TikTok Sans, Playfair Display e Anton).

## Encaixe no 05-Editor (Fluxo 1)

- **Substitui o Remotion, não complementa.** Mesma função (render quadro a quadro da composição), outro motor.
- **A API é parecida, mas não é o pacote `remotion`.** O raea exporta de `"raea"` nomes iguais aos do Remotion (`AbsoluteFill`, `Composition`, `registerRoot`, `interpolate`, `useCurrentFrame`, `useVideoConfig`, `Sequence`, `Freeze`, `Img`, `spring`, `Easing`, `staticFile`, `delayRender`, `continueRender`, `Series`; ver `sdk/raea/src/prelude.ts`/`index.tsx`). O release 0.1.3 trata `useVideoConfig` dentro de `Sequence` "como no Remotion".
- Código do 05-Editor que usa e **não** encontrei no raea: `OffthreadVideo` (o raea tem `Video`; equivalência [INCERTO]), `calculateMetadata`/`CalculateMetadataFunction` (usado em `Lote.tsx` e `TextoSobreClipe.tsx`; [INCERTO] se existe com esse nome), e `@remotion/google-fonts`.
- Então `estilo.tsx` e `Lote.tsx` **não rodam sem mexer**: seria preciso trocar os imports, trocar as fontes, trocar `OffthreadVideo` e conferir `calculateMetadata`, e depois comparar o resultado quadro a quadro. No SDK público da v0.1.8 (`sdk/video/src/registry.tsx`), `CompositionProps` não declara `calculateMetadata` e existe `Video`; a equivalência funcional com `OffthreadVideo` e `calculateMetadata` continua **sem teste**. O tamanho do porte (pequeno a médio) é **estimativa minha**, não medida.
- Também há as diferenças de CSS do raea (flex precisa de `display: flex`, `content-box` por padrão, `borderStyle` desenha os quatro lados), que podem mudar o visual das legendas e títulos.

## Como usar

1. Não instalar agora. Se o gatilho aparecer, testar numa **cópia** do 05-Editor, numa versão fixa (`RAEA_VERSION=0.1.8`; o instalador usa a tag literal e não resolve curinga como `0.1.x`), nunca rodando o instalador direto na produção.
2. Instalador oficial: ler o script (já li: `curl -fsSL https://raea.io/install`). Ele grava em `~/.raea`, liga em `~/.local/bin` e, **sem a opção certa, remove e recopia as skills homônimas em `~/.claude/skills`** (laço `rm -rf` + `cp -R` do script). Usar `RAEA_NO_SKILLS=1` e versão exata (`RAEA_VERSION=0.1.8`), numa cópia isolada. `RAEA_SKILLS` é variável do wrapper do media-tooling, não do instalador oficial.
3. Portar `Amostras`/`Lote` com um clipe e comparar tempo e aparência com a saída do Remotion.

## Riscos e custos

- **Maturidade:** 5 semanas, release quase diária, ~10 RCs nesta semana, Windows "o menos testado". Exigir semanas sem RC antes de pensar em produção.
- **Licença FSL:** uso interno permitido; oferecer o raea ou um substituto dele a terceiros numa oferta comercial não. Vira Apache-2.0 dois anos depois de cada versão. Se a Async Studio um dia vender render como serviço, rever.
- **Telemetria — separar motor e app:** o **motor** (CLI, sem app) não envia telemetria, relatório de falha nem checa atualização, segundo o README; `RAEA_OFFLINE=1` recusa qualquer rede; só sai o que você pede (URL remota, modelo baixado no primeiro uso, `raea gen` com chave sua) e o `raea bug` (só texto, com caminhos, emails e chaves removidos; `--dry-run` mostra). O **app desktop** é outra coisa: a política (raea.io/privacy, atualizada em 2026-11-13) diz que no **plano Free fora da UE/EEE/Reino Unido/Suíça (inclui o Brasil) estatísticas de uso e relatórios de falha são obrigatórios e não dá para desligar**; só Pro/Team podem desligar. O app também avisa de versão nova e, no Mac, se atualiza sozinho (README). Para o 05-Editor, usar só o motor via CLI evita isso. Não medi o tráfego: [INCERTO].
- **Instalador:** baixa o tarball do GitHub Releases (`shinyobjectz/raea`), confere o `.sha256` e instala; no Linux exige glibc 2.39 e AVX. O tarball traz ffmpeg LGPL e git empacotados; **não abri o conteúdo** (não instalei nada): [INCERTO] o que roda além do `raea`.
- **Hardware:** o ganho depende de GPU (VideoToolbox no Mac); sem GPU decente perde a vantagem. Sem render em nuvem.
- **Dependência de uma pessoa:** copyright de Shane Murphy; 8 contribuidores; risco de abandono ou mudança de licença é real num projeto novo.
- **ADR:** não encontrei ADR em `empresa/produtos/` sobre motor de render que conflite; a decisão vigente é a do `PLANO.md` do 05-Editor (Remotion). [INCERTO]: não reli os ADRs agora.

## Cruzamento com a pesquisa de 2026-11-26

A seção 2.4 do relatório "8 ferramentas" dá ao raea prioridade **ALTA** e manda "testar em projetos pequenos" e "criar um vídeo piloto de 30–60 segundos e comparar tempo de produção e qualidade com Remotion". **Isso contradiz o vault**: o gatilho desta ficha é o render do Remotion virar gargalo **medido** no Fluxo 1 (ou um avulso com 3D pesado), e nenhuma das duas coisas aconteceu. O relatório não traz benchmark nem dor nova; é consolidação sem teste. A própria lista de usos dele ("fábrica de vídeos técnicos com roteiro JSON, templates 9:16") é o papel que o Remotion já cumpre.

**O anel continua `avaliar`.** O projeto cresceu, mas continua com release diária e RC várias vezes por dia, o oposto do critério "semanas sem RC" desta ficha.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Valor verificado (fonte, 2026-11-26) |
| --- | --- | --- |
| Versão 0.1.10 | Confere | `v0.1.10` publicada em 2026-11-26 11:32 UTC, depois de `v0.1.10-rc1` a `rc6` entre 25 e 26/11 (`gh api .../releases`). A versão fixa sugerida acima (`RAEA_VERSION=0.1.8`) ficou duas versões atrás; num teste, fixar a estável do dia e registrar qual foi. |
| Licença FSL-1.1-ALv2, restrição a uso concorrente, vira Apache-2.0 depois | Confere | `LICENSE` ("Functional Source License, Version 1.1, ALv2 Future License"); GitHub mostra `NOASSERTION`. Correto também o "engine gratuita não equivale a open source irrestrito". |
| "Engine grátis" | Confere | Ver preços acima (lidos em 2026-11-20; não reli em 2026-11-26). |
| Renderização em GPU, timeline, 3D, skills para agentes | Confere | README e instalador (que copia skills para `~/.claude/skills`, ver "Como usar"). "Inspeção de frames": o `raea check` acima é o mais próximo. |
| Filmes de exemplo em `shinyobjectz/raea-films` | Confere | Repositório existe: 17 estrelas, Apache-2.0, push em 2026-11-23. |
| "GPU e compatibilidade Windows/macOS precisam de teste" | Confere, incompleto | Também roda em Linux x86_64 (glibc 2.39 + AVX); Windows é "o menos testado" segundo o README. |
| Prioridade ALTA, piloto contra o Remotion | **Não confere com o vault** | Ver acima. |
| Estrelas e contribuidores (a ficha dizia ~2,8 mil e 8) | Atualizado | 5.275 estrelas, 422 forks, 12 contribuidores, push em 2026-11-26. Quase dobrou em 6 dias. |

Comparação entre os motores: [[motores-de-video-por-codigo]].

## Ver também

- [[remotion]] · [[hyperframes]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/shinyobjectz/raea](https://github.com/shinyobjectz/raea): README, `LICENSE` (FSL-1.1-ALv2), `sdk/raea/src/prelude.ts` e `index.tsx`, `sdk/raea/package.json`, releases v0.1.8 e RCs, PR #3 (lidos em 2026-11-20)
- [raea.io/install](https://raea.io/install): script do instalador, lido sem executar (2026-11-20)
- [kumanday/media-tooling `docs/RAEA.md`](https://github.com/kumanday/media-tooling/blob/main/docs/RAEA.md): benchmark de terceiro e limites do piloto (2026-11-20)
- `05-Editor/remotion/src/*.tsx`: imports usados hoje (lidos em 2026-11-20)
- [github.com/shinyobjectz/raea](https://github.com/shinyobjectz/raea): `gh api` (estrelas, releases v0.1.10 e RCs, contribuidores) e `LICENSE` (lidos em 2026-11-26); [shinyobjectz/raea-films](https://github.com/shinyobjectz/raea-films) (2026-11-26)
- Relatório "Pesquisa tecnológica — 8 ferramentas", seção 2.4 (2026-11-26, consolidação sem teste)
