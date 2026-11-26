---
titulo: "HeyGen (avatares) — SaaS de apresentador virtual, avatar com a sua imagem e tradução de vídeo"
resumo: "Serviço pago da HeyGen (a mesma empresa do HyperFrames) para vídeos com avatar, clone de imagem e voz e localização. Creator US$ 29/mês (US$ 24 no anual), Pro a partir de US$ 49, API cobrada à parte e pré-paga. Sem demanda de avatar nos projetos. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, avatar, saas]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: cliente pagar por vídeo de treinamento, onboarding ou produto com apresentador virtual, ou pela tradução de um vídeo com sincronia labial, em que gravar com pessoa real não é viável. Assinar só durante o projeto."
quando_nao_usar: "Vlog, POV e conteúdo do seu perfil (a sua presença é o conteúdo); avatar ou voz de pessoa sem consentimento escrito; plano Free em material publicado (marca d'água); pipeline automático pela API sem orçamento definido."
pre_requisito: "Demanda paga validada, consentimento de imagem e voz registrado e orçamento de créditos definido antes de começar."
---

# HeyGen (avatares)

> **Radar: ⏳ avaliar.** Ferramenta madura para um tipo de vídeo que você não faz hoje. Só entra com cliente pagando e consentimento de imagem resolvido.

## O que é

SaaS da HeyGen para criar vídeo com avatar: apresentadores prontos (500+ no Free), avatar a partir de um vídeo seu (Custom Video Avatar), Photo Avatar, sincronia labial, clone de voz e tradução de vídeo. Tem API, uma CLI open source (`heygen-com/heygen-cli`, Apache-2.0) e, segundo resultados de busca, MCP e skills incluídos no pay-as-you-go. A mesma empresa mantém o [[hyperframes]] (Apache-2.0), que é outra coisa: um framework de vídeo em HTML. Esta ficha é só do produto de avatares.

**Preços oficiais** (heygen.com/pricing, lido em 2026-11-26):

| Plano | Mensal | O que inclui (resumo da página) |
| --- | --- | --- |
| Free | US$ 0 | 3 vídeos/mês de até 1 min, com marca d'água; 1 Custom Video Avatar |
| Creator | US$ 29 (US$ 24/mês no anual) | 600 créditos, vídeos de até 30 min, sem marca d'água, 1080p |
| Pro | a partir de US$ 49 | 1.000 créditos, 4K, 1 clone de voz profissional (a faixa Pro vai até 100 mil créditos por US$ 4.300) |
| Business | US$ 149 + US$ 20/assento | 1.500 créditos, vídeos de até 60 min, 5 avatares |
| Enterprise | sob consulta | sem limite de duração |

**API:** não entra nos planos; é cobrada à parte, em créditos pré-pagos. Os créditos pay-as-you-go expiram em 12 meses (central de ajuda, atualizada em 2026-11-09). Os valores por segundo não estavam no texto que consegui ler: [INCERTO]. Um resultado de busca cita entrada de US$ 5 e cerca de US$ 0,0667/s no Avatar IV, sem confirmação na página oficial.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Serviço em nuvem para avatares, apresentadores virtuais e localização | ✅ | heygen.com/pricing |
| Free 3 vídeos/mês com marca | ✅ (até 1 min cada) | heygen.com/pricing |
| Creator US$ 29/mês | ✅ (US$ 24 no anual) | heygen.com/pricing |
| Pro US$ 49/mês | ✅ "a partir de" US$ 49 | heygen.com/pricing |
| API com cobrança própria | ✅ pré-paga, créditos expiram em 12 meses | central de ajuda HeyGen |
| API, MCP e skills | API ✅; CLI ✅ (`heygen-cli`); MCP e skills [PROVÁVEL], vistos só em resultado de busca | `gh api orgs/heygen-com/repos`, busca |
| Não citado: plano Business (US$ 149 + US$ 20/assento) | — | heygen.com/pricing |

## Quando usar

- Vídeo de treinamento ou onboarding de cliente em vários idiomas, com apresentador virtual e roteiro aprovado.
- Traduzir um vídeo existente com sincronia labial, com autorização de quem aparece.

## Quando não usar

- No seu conteúdo: o formato é você falando.
- Combinado como "motor" no 05-Editor: o motor é o [[remotion]]. Um avatar seria um clipe externo entrando no Lote.

## Riscos e custos

- **Créditos:** custo por vídeo varia com o modelo de avatar e a duração; o plano sobe rápido.
- **Imagem e voz:** consentimento escrito de qualquer pessoa clonada (LGPD: dado biométrico).
- **Dependência externa:** o avatar e o clone ficam na conta da HeyGen.

## Ver também

- [[hyperframes]] · [[elevenlabs]] · [[remotion]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [heygen.com/pricing](https://www.heygen.com/pricing): planos e preços (lido em 2026-11-26)
- [Central de ajuda: HeyGen API pricing explained](https://help.heygen.com/en/articles/10060327-heygen-api-pricing-explained): API pré-paga, validade dos créditos (lido em 2026-11-26)
- [github.com/heygen-com](https://github.com/heygen-com): repositórios públicos, `heygen-cli` (via `gh api` em 2026-11-26)
