# 🏢 Empresa — Async Studio

> Tudo sobre a empresa: quem somos, como a marca se apresenta, os produtos que construímos e como vendemos.

| Pasta | O que tem |
| --- | --- |
| `marca/` | Brand guidelines, paleta de cores, tom de voz |
| `design-system/` | Tokens CSS e regras de UI |
| `produtos/` | Visão de cada produto (Encaixe, AsyncHub, site institucional) e as decisões de arquitetura (ADRs) |
| `negocio/` | Prospecção, mídia paga, SEO/AEO e estratégia comercial |

Ferramentas avaliadas para os produtos (Chatwoot, Cal.diy, Supabase, Resend…) ficam no [radar](../radar/README.md), com link para cá.

## 📚 Índice

<!-- INICIO:INDICE (gerado por scripts/gerar-indices.py — não editar à mão) -->

### Design System & UI

- [Tokens CSS e Sistema de Design — Async](design-system/tokens-css.md) — Tokens de tipografia, espaçamento, bordas e sombras prontos para copiar em CSS/Tailwind.

### Marca & Identidade

- [Brand Guidelines — Async Studio](marca/brand-guidelines.md) — Identidade institucional, proposta de valor, visão e posicionamento do Async Studio.
- [Paleta de Cores e Tokens Visuais — Async](marca/paleta-de-cores.md) — Especificações de cores, tokens CSS e diretrizes de contraste para produtos e site do Async Studio.
- [Tom de Voz e Comunicação — Async](marca/tom-de-voz.md) — Diretrizes de redação técnica, tom de voz e copywriting para produtos e comunicação da Async.

### Negócio & Marketing

- [AEO/GEO — otimizar conteúdo para ser citado por IA generativa](negocio/aeo-geo-otimizacao-para-ia.md) — AEO e GEO são o mesmo campo sem consenso de nome: estruturar conteúdo para ChatGPT, Perplexity e AI Overviews citarem como fonte. Técnica concreta, aplicável já ao SEO da Hamidi.
- [Mensagem a leads e ofertas da Async (promoção até 31/12/2026)](negocio/mensagem-a-leads-e-ofertas.md) — Estrutura do primeiro contato com lead (quem é, contato anterior, dor verificável, pergunta, prévia sem compromisso, saída explícita), as regras de envio e a tabela de ofertas da Async válida até 31/12/2026.
- [Prospecção B2B e mídia paga — quando essas ferramentas passam a valer](negocio/prospeccao-e-midia-paga.md) — Apollo.io, ZoomInfo e Windsor.ai: custo real, portão de cada uma e o que a LGPD exige.

### Produtos & ADRs

- [ADR 001 — Plataforma de observabilidade padrão](produtos/adr-001-observabilidade.md) — Sentry no free tier, instrumentado via OpenTelemetry, como padrão para projeto novo. Proposta.
- [Site Institucional — Async Studio](produtos/site-institucional.md) — Arquitetura, páginas, stack e diretrizes de deploy do site institucional do Async Studio.
- [Visão do Produto — AsyncHub CRM](produtos/app-asynchub.md) — Plataforma central de gestão de clientes, leads e automação de processos internos da Async.
- [Visão do Produto — Encaixe (Agendamento Inteligente)](produtos/app-encaixe.md) — Arquitetura, objetivos de negócio e decisões técnicas do aplicativo Encaixe.

<!-- FIM:INDICE -->
