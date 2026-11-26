---
titulo: "Vox-Style Video Skill (explainer-shorts) — skill de explicativo estilo colagem, sobre o HyperFrames"
resumo: "Skill 'explainer-shorts' de Moe Lueker, distribuída como ZIP no Gumroad (preço livre a partir de US$ 0, MIT), que faz explicativos verticais estilo colagem com HyperFrames. Depende de um motor que está em avaliar, o 05-Editor não tem formato de explicativo e o espelho no GitHub prometido não foi encontrado. Avaliar, como referência de método."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, skills]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: skill
quando_usar: "Se o HyperFrames entrar em teste para um explicativo avulso (vertical, até 60 s, narrado): ler a skill como referência de roteiro, linguagem visual e checagem de qualidade, junto com a vox-explainer oficial da comunidade HyperFrames, e escolher uma das duas."
quando_nao_usar: "Formatos atuais do 05-Editor (POV, vlog de rotina, texto sobre clipe: imagem real, corte seco); como segunda skill de explicativo ao lado da vox-explainer; instalar a partir de cópia em repositório de terceiro; usar logo ou nome da Vox no resultado."
pre_requisito: "HyperFrames em teste num avulso aprovado; ZIP baixado do Gumroad do autor e lido inteiro (scripts incluídos) antes de rodar."
---

# Vox-Style Video Skill (explainer-shorts)

> **Radar: ⏳ avaliar.** Material de método bem escrito, mas preso a um motor que não é o do 05-Editor e para um formato (explicativo) que o canal ainda não faz.

## O que é

Produto "Vox-Style Video Skill for Claude Code (FREE)" no Gumroad de **Moe Lueker** (`moelueker.gumroad.com`). O nome interno da skill é **`explainer-shorts`**. Não é motor nem modelo: é um `SKILL.md` com referências, scripts e um projeto-modelo para o agente montar explicativos verticais (menos de 60 s) em estilo colagem de papel com meio-tom, narração e legenda sincronizada, renderizados no [[hyperframes]].

Dados lidos na página do Gumroad em 2026-11-26:

- Preço **US$ 0+** (preço livre; sugestão de US$ 9), 3 avaliações (média 5,0), um ZIP de 9,5 MB, atualizado em 2026-09-12.
- Conteúdo anunciado: a skill, um projeto de referência "que passa no lint e renderiza em cerca de 19 s", modelos de cena, regras de tempo e estilos de legenda, instruções de instalação do HyperFrames e, opcionalmente, do MCP da HeyGen para apresentador com avatar. "21 arquivos, licença MIT, espelhado no GitHub."

**Espelho no GitHub: não encontrado.** Busquei por nome, usuário e código: não há repositório do autor. A única cópia pública que achei está dentro de um repositório de terceiro sem relação aparente (`mgmassandgrass-art/Mass-Grass`, 0 estrelas, sem licença no repositório), em `.claude/skills/explainer-shorts/`. Nessa cópia: `LICENSE` MIT com copyright de **Zena Labs LLC**; o README traz o link de clone ainda como `github.com/YOUR-USERNAME/vox-style-video-skill`, cita o canal "@MoeLueker" e um link de indicação para assinar a HeyGen. Não instalei nem rodei nada; li só os textos.

**Como funciona (lido no `SKILL.md` da cópia):** pesquisa o tema, escreve o roteiro por batidas, trava uma linguagem visual, gera a narração, sincroniza legendas por palavra e renderiza. Voz: MCP da HeyGen se conectado; senão, um TTS melhor do projeto (cita ElevenLabs com timestamps por caractere); senão, `npx hyperframes tts` local. Parte de um modelo pronto (`template/`) em vez de criar do zero.

**Alternativa oficial do mesmo ecossistema:** `vox-explainer`, em `heygen-com/hyperframes-community-skills` (Apache-2.0, 300 estrelas, skill adicionada em 2026-08-25), faz explicativo estilo colagem de 60–90 s, com aprovação de design estático, checagens numéricas e regra de pedir permissão antes de usar TTS pago. Declara que é inspirada na Vox, sem afiliação. É auditável no GitHub, ao contrário do ZIP.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório ("Relatório HyperFrames e agentes") | Confere? | Valor verificado |
| --- | --- | --- |
| Nome "explainer-shorts", autor Moe Lueker | Confere | Página do Gumroad (vendedor "Moe Lueker") e `name: explainer-shorts` no `SKILL.md`. O copyright do `LICENSE` é de Zena Labs LLC. |
| Licença MIT e pagamento voluntário | Confere | Gumroad: US$ 0+, "MIT licensed"; `LICENSE` MIT na cópia. |
| Usa HyperFrames e ferramentas de áudio; não é motor | Confere | `SKILL.md` ("The engine: HyperFrames"). |
| Sem API nem MCP próprios | Confere | Usa o MCP da HeyGen, opcional. |
| "Vídeo de demonstração patrocinado pela HeyGen" | [INCERTO] | Não vi o vídeo. O que confirmei: o README tem link de indicação para a HeyGen (interesse comercial do autor no apresentador pago). |
| "ZIP não inspecionado integralmente" | Continua | Não baixei o ZIP; li a cópia de terceiro, que pode não ser idêntica. |
| Veredito "baixar e testar em sandbox" | Não confere com o vault | Sem gatilho: o motor (HyperFrames) está em avaliar e o 05-Editor não tem formato de explicativo. |
| "Prioridade alta para estudo" | Parcial | Útil como referência de método (roteiro por batidas, linguagem visual travada, checagem antes de mostrar), não como dependência. |

## Quando usar

- Só se o HyperFrames entrar em teste para um explicativo avulso. Aí, ler esta skill e a `vox-explainer` como referência, escolher **uma** e instalar a partir da fonte original.
- Como leitura para escrever uma skill própria de explicativo (o próprio relatório recomenda isso e está certo).

## Quando não usar

- Nos formatos atuais do 05-Editor: imagem real, corte seco, pouca tipografia.
- Ao lado da `vox-explainer`: as duas fazem o mesmo.
- Instalando da cópia em repositório de terceiro: não há garantia de que é a versão do autor.
- Com nome, logo ou vinheta da Vox no vídeo publicado.

## Como usar

1. Confirmar o gatilho (HyperFrames em teste num avulso aprovado).
2. Baixar o ZIP no Gumroad do autor (não de cópias), ler `SKILL.md`, `scripts/` (`qc.py`, `make_us_map.py`) e `references/` antes de rodar.
3. Rodar numa cópia de projeto, sem MCP da HeyGen e sem TTS pago no primeiro teste (`npx hyperframes tts` local).

## Riscos e custos

- **Distribuição fora do GitHub:** ZIP no Gumroad, sem histórico de versões nem diff; o espelho prometido não foi encontrado.
- **Dependência de motor em avaliar:** sem HyperFrames, a skill não serve.
- **Custos escondidos:** HeyGen (apresentador) e ElevenLabs (voz) são pagos; o README empurra a HeyGen com link de indicação.
- **Marca de terceiro:** "estilo Vox" é inspiração visual; usar nome ou logo da Vox é outro problema.
- Tokens: explicativo com pesquisa, roteiro e várias cenas consome bastante; o relatório cita relatos de consumo alto, sem medição.

## Ver também

- [[hyperframes]] · [[gbro-collage-broll]] · [[lemo-opuscar]] · [[motores-de-video-por-codigo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [moelueker.gumroad.com/l/vox-style-video-skill-claude](https://moelueker.gumroad.com/l/vox-style-video-skill-claude): descrição, preço, avaliações, tamanho e data do arquivo (lido em 2026-11-26)
- Cópia de terceiro `mgmassandgrass-art/Mass-Grass`, pasta `.claude/skills/explainer-shorts/`: `SKILL.md`, `README.md`, `LICENSE` (lidos via `gh api` em 2026-11-26)
- [heygen-com/hyperframes-community-skills, `skills/vox-explainer`](https://github.com/heygen-com/hyperframes-community-skills/tree/main/skills/vox-explainer): `SKILL.md` e histórico (lidos em 2026-11-26)
- Relatório "Relatório HyperFrames e agentes" de 2026-11-26, seção 02 (consolidação sem teste)
