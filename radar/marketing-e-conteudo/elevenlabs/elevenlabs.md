---
titulo: "ElevenLabs — SaaS de voz por IA (TTS, clonagem, dublagem) com API"
resumo: "Plataforma paga de voz com pt-BR explícito no Multilingual v2. Free sem licença comercial; uso comercial a partir do Starter (US$ 6/mês, 30 mil créditos). Opção premium para quando a voz local não bastar, nunca dependência obrigatória. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, voz, tts, saas]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: narração ou dublagem em pt-BR para material pago (anúncio, vídeo de cliente) em que o teste de audição do Kokoro ou do VoiceStudio não atingiu a qualidade; ou cliente que paga a voz premium. Assinar mês a mês no plano que cubra o volume."
quando_nao_usar: "Plano Free em qualquer material comercial (não tem licença comercial); alto volume econômico (a voz local é grátis por caractere); dado confidencial de cliente sem autorização; clonar voz de terceiro sem consentimento escrito; como única opção de voz amarrada no código."
pre_requisito: "Teste de audição comparando com a opção local; plano Starter ou acima para uso comercial; consentimento registrado de qualquer voz clonada."
---

# ElevenLabs

> **Radar: ⏳ avaliar.** É a referência de qualidade e a mais simples de usar, mas cobra por caractere. Entra como opção paga quando uma voz local não bastar e alguém pagar por isso.

## O que é

SaaS de voz: texto para fala, clonagem instantânea e profissional, dublagem, efeitos e fala para texto (Scribe), com API e SDK. Modelos de TTS atuais (documentação, 2026-11-26): Eleven v4 e v4 Turbo, Eleven v3 e v3 Conversational, **Multilingual v2 (cita "Portuguese (Brazil, Portugal)" explicitamente)** e Flash v2.5; Flash v2 é só inglês.

**Preços oficiais** (elevenlabs.io/pricing, lido em 2026-11-26, sem impostos):

| Plano | Mensal | Créditos/mês | Licença comercial | Clonagem |
| --- | --- | --- | --- | --- |
| Free | US$ 0 | 10.000 | Não | — |
| Starter | US$ 6 (1º mês US$ 1) | 30.000 | Sim | Instantânea |
| Creator | US$ 22 (1º mês US$ 11) | 121.000 | Sim | Instantânea + 1 profissional |
| Pro | US$ 99 | 600.000 | Sim | + profissional |
| Scale | US$ 299 | 1.800.000 | Sim | 3 profissionais |
| Business | US$ 990 | 6.000.000 | Sim | 10 profissionais |

TTS gasta 1 crédito por caractere; os créditos são compartilhados entre os produtos. Anual: "2 meses grátis". Havia promoção de Black Friday até 1º de dezembro de 2026; não use como preço de referência.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Plataforma de fala, clonagem, dublagem e áudio | ✅ | site e documentação |
| Free 10 mil créditos; Starter US$ 6/30 mil; Creator US$ 22/121 mil; Pro US$ 99/600 mil | ✅ todos conferem | elevenlabs.io/pricing |
| Licença comercial a partir do Starter | ✅ | elevenlabs.io/pricing |
| API e SDK | ✅ | documentação |
| Não citado: há planos Scale (US$ 299) e Business (US$ 990) | — | elevenlabs.io/pricing |

## Quando usar

- Voz para material que outra pessoa paga, depois de perder o teste às cegas contra o [[kokoro-tts]] ou o [[voicestudio]].
- Dublagem de um vídeo seu para outro idioma com a **sua** voz clonada.

## Quando não usar

- Volume alto e barato: a conta por caractere cresce rápido. 1.000 caracteres dão cerca de 1 minuto de áudio (estimativa do card do Kokoro), então 30 mil créditos ≈ 30 minutos por mês.
- Plano Free em qualquer coisa publicada pela Async.
- Voz de cliente ou de terceiro sem autorização escrita: voz é dado biométrico (LGPD).

## Como usar

1. Escrever a chamada de voz atrás de uma interface própria (`gerarVoz(texto, voz)`), para trocar de provedor sem reescrever o pipeline.
2. Cachear o áudio por texto + voz + modelo, para não pagar duas vezes pelo mesmo trecho.
3. Assinar por mês, só no período do projeto.

## Riscos e custos

- **Custo recorrente por uso**, que sobe de faixa sem aviso no volume.
- **Dependência externa:** mudança de preço ou de modelo afeta o projeto. A interface própria reduz isso.
- **Dados:** o texto e a voz clonada vão para o servidor da ElevenLabs. [INCERTO]: não li a política de retenção e de treino nesta ficha.

## Ver também

- [[kokoro-tts]] · [[voicestudio]] · [[heygen]] · [[podcastfy]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [elevenlabs.io/pricing](https://elevenlabs.io/pricing): planos, créditos, licença comercial (lido em 2026-11-26)
- [elevenlabs.io/docs/overview/models](https://elevenlabs.io/docs/overview/models): modelos e idiomas (lido em 2026-11-26)
