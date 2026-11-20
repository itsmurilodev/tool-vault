---
titulo: "Mailflare — e-mail no seu domínio, agenda, booking e drive self-hosted na Cloudflare"
resumo: "Alternativa AGPL ao Google Workspace que roda em Cloudflare Workers ou Docker, com recebimento grátis pelo Email Routing e envio pelo Resend (3 mil/mês grátis). Projeto de 6 meses e um mantenedor principal: avaliar só se a Async precisar de caixas @dominio sem pagar Workspace; para só ter contato@, o Email Routing sozinho resolve com menos peças."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, email, self-hosted, cloudflare, open-source]
status: ativo
atualizado: 2026-11-19
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "A Async precisa de várias caixas @dominio (compartilhadas, com acesso controlado) e você não quer pagar Google Workspace por pessoa; ou como referência de código do fluxo 'agente redige, humano aprova o envio' para o suporte do AsyncHub."
quando_nao_usar: "Para ter só um contato@ (Cloudflare Email Routing encaminhando ao Gmail resolve sem app para manter); como e-mail principal da empresa sem backup testado; com token da Cloudflare de permissão ampla numa conta que tem domínios de cliente."
pre_requisito: "Domínio na Cloudflare; conta Resend (já adotado) ou SES para envio; token da Cloudflare com escopo mínimo; um domínio secundário para o teste antes de mexer no MX do domínio principal."
---

# Mailflare

> **Radar: ⏳ avaliar.** O produto é bom e o reel descreve bem o que ele faz. O problema é o estágio: e-mail é a peça que não pode cair, e o projeto tem seis meses e um mantenedor principal. Só vale se você quiser caixas de verdade no domínio sem pagar Workspace, e primeiro num domínio secundário.

## O que é

- Repositório [`hieunc229/mailflare`](https://github.com/hieunc229/mailflare), licença **AGPL-3.0**. Site mailflare.co.
- Números de 2026-11-19 (API do GitHub): criado em 2026-05-26, ~7,2 mil estrelas, ~1,2 mil forks, 42 issues abertas, push no mesmo dia. O autor tem ~373 commits e o segundo, 26: **projeto de um mantenedor principal**.
- Stack: Next.js + TypeScript rodando como **Cloudflare Worker** (D1, R2, Queues) ou num contêiner Docker com SQLite. Banco trocável por `DATABASE_URL` (Postgres, MySQL, Turso, Supabase, Neon).
- Apps: **e-mail** em domínio próprio (caixas pessoais ou compartilhadas, regras de roteamento), **calendário** com convite por e-mail, **booking** (link público de agendamento), **drive**, **agentes de IA** (buscar e-mail, rascunhar resposta, mexer na agenda) e **servidor MCP** para Claude e outros. Importa de IMAP, Gmail Takeout, `.eml` e `.mbox`. Interface em 34 idiomas, com pt-BR.
- Tem versão hospedada (Mailflare Cloud) "a partir de US$ 4". [INCERTO] Preço por caixa ou por conta não conferido.

## O que o reel disse vs o que é fato

| Reel (@igao.ia) | Verificado na fonte |
| --- | --- |
| Recebimento grátis e até 3.000 envios por mês | Correto, mas os 3 mil são o **plano grátis do Resend**, não do Mailflare. Enviar pela própria Cloudflare exige o Workers Paid (US$ 5/mês) |
| Instala com Claude Code | O README traz um prompt pronto para agente com terminal. Ele pede dois tokens e manda o agente não imprimi-los |
| Calendário consultado pelo Claude via MCP | Existe endpoint `/mcp` autenticado por chave de API |
| "Sem precisar do Calendly" | Existe página de booking, mas simples. Não faz fila de espera nem encaixe |

## Ponto de atenção: o `CF_TOKEN`

O deploy exige um token da Cloudflare com **DNS:Edit, Zone Settings:Edit e Email Routing em todas as zonas** da conta. Se a sua conta Cloudflare também tem domínio de cliente, esse token alcança o DNS deles. Use uma conta Cloudflare só para o e-mail ou restrinja o token à zona do domínio, e teste se o app continua funcionando.

## Quando usar

- A Async passa a ter mais de uma pessoa precisando de caixa @dominio, com caixa compartilhada (suporte@, financeiro@), e o custo do Workspace por pessoa pesa.
- Como **referência de código** para o suporte do [[app-asynchub]]: o `AGENTIC.md` do repositório documenta um desenho bom de agente de e-mail, em que o agente só rascunha e todo envio passa por aprovação humana registrada no servidor. Ele compara com o `cloudflare/agentic-inbox` e aponta que lá o MCP envia sem aprovação de verdade.

## Quando não usar

- Se a necessidade é só **ter um contato@** respondendo: o Cloudflare Email Routing (grátis) encaminha para o Gmail e o Gmail envia "como" contato@ pelo SMTP do [[email-transacional]] (Resend). Zero app para manter.
- Como e-mail único da empresa sem rotina de backup testada. Perder e-mail de cliente custa mais que a mensalidade do Workspace.
- Para substituir o Encaixe ou o Cal.diy: o booking é básico.

## Como usar

1. Crie uma conta Cloudflare separada (ou use um domínio secundário) e um token restrito.
2. Use o botão *Deploy to Cloudflare* ou o prompt do README num agente. Mantenha o nome do Worker `mailflare`, que o README diz ser obrigatório.
3. Configure o envio pelo Resend e confira SPF, DKIM e DMARC num teste de entregabilidade (ex.: mail-tester) antes de usar com cliente.
4. Use por duas a quatro semanas: chegou tudo? foi para spam? o backup restaura? Só depois pense em mover o MX do domínio principal.
5. Fixe a versão: o projeto publica mudanças quase todo dia.

## Riscos e custos

- **Custo:** domínio + Workers Paid (US$ 5/mês) se enviar pela Cloudflare; grátis com Resend até 3 mil envios/mês.
- **Licença AGPL-3.0:** uso interno sem modificar é tranquilo. Se você modificar e oferecer como serviço a cliente, precisa publicar o código.
- **Manutenção:** um mantenedor, release diária; atualizar quebra é risco real em infraestrutura crítica.
- **Dado pessoal:** e-mails de cliente ficam no seu D1/R2. Backup e acesso passam a ser responsabilidade sua (LGPD).

## Ver também

- [[email-transacional]] · [[cal-diy]] · [[app-encaixe]] · [[app-asynchub]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- Reel de @igao.ia (instagram.com/reel/Dfw9TPbtLOP), lido em 2026-11-19. O nome do projeto aparece no terminal do vídeo (`~/mailflare`).
- [README](https://github.com/hieunc229/mailflare), `LICENSE`, `docs/security.md`, `AGENTIC.md` e API do GitHub (estrelas, contribuidores, datas), lidos em 2026-11-19.
