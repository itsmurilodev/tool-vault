---
titulo: "Cal.diy — agendamento open source (fork MIT do Cal.com)"
resumo: "Versão comunitária do Cal.com sem o código enterprise, 100% MIT, só self-host. Para você, é livro-texto do Encaixe (fuso, disponibilidade, conflito de agenda), não backend; o próprio README desaconselha produção."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, open-source, agendamento, encaixe]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Como referência de código ao implementar ou depurar horários, fuso, disponibilidade e conflito de agenda no Encaixe; sendo MIT, dá para reaproveitar um trecho com atribuição."
quando_nao_usar: "Como backend do Encaixe ou em produção (o próprio README recomenda uso pessoal, não produção)."
pre_requisito: "Nenhum para leitura do código."
---

# Cal.diy

> **Radar: ✅ adotar, como referência de código.** Concorrente do Encaixe e livro-texto ao mesmo tempo.

## O que é

`calcom/cal.diy` (50 mil estrelas). Fork comunitário do Cal.com **sem** o código enterprise (times, workflows, SSO, insights), 100% MIT e sem versão hospedada. O README avisa: *"strictly recommended for personal, non-production use"*, e o self-host exige administração avançada de servidor e banco.

## Quando usar

- Ao implementar ou depurar a lógica de horários do [[app-encaixe]]: fuso horário, horário de verão, buffers, conflito com calendário externo, lembretes. Leia como o Cal.diy resolve o caso antes de inventar.
- Para aproveitar um trecho de código: o MIT permite, desde que você mantenha o aviso de copyright.

## Quando não usar

- Como backend do Encaixe: o diferencial do Encaixe (fila de espera e encaixe automático) não existe nele, e o próprio projeto desaconselha produção.

## Como usar

1. Clone para leitura (`git clone --depth 1`) e procure o módulo do caso que você está resolvendo.
2. Ao copiar código, registre a origem no commit e mantenha o aviso MIT.

## Cruzamento com a pesquisa de 2026-11-26

O relatório "20 ferramentas para software, IA e automação" dá ao Cal.diy prioridade média e o veredito "adotar como módulo de sites se houver demanda concreta", com a ideia de integrar reservas aos sites de barbearias, clínicas e consultorias e criar lead no Twenty. Conferido na fonte em 2026-11-26:

| Afirmação do relatório | Verificado |
| --- | --- |
| Edição comunitária virou projeto separado, sob MIT | Confere: fork do Cal.com sem código enterprise, "100% MIT", sem versão hospedada |
| "Não presumir paridade com o Cal.com comercial" | Confere: times, organizações, insights, workflows e SSO/SAML foram removidos |
| "APIs e webhooks precisam ser confirmados" | Não conferi nesta edição [INCERTO] |
| Usar como módulo de reservas em sites de clientes | **Contradiz a fonte e o vault.** O README avisa "strictly recommended for personal, non-production use" e manda usar o Cal.com para uso comercial. E agendamento para clientes de serviço é o terreno do [[app-encaixe]], produto da própria Async: oferecer Cal.diy a clientes seria concorrer consigo mesmo |
| "Evolução independente requer acompanhamento" | Confere: última release `v6.2.0` em 2026-03-01, mas commits seguem (último em 2026-11-13) |

Dados atuais (API do GitHub, 2026-11-26): ~50,4 mil estrelas, ~15,8 mil forks, licença MIT; a contagem de contribuidores (~989, com anônimos) herda o histórico do Cal.com.

**Efeito na ficha:** nada muda. Segue em adotar **só como referência de código** para o Encaixe; não vira módulo de site de cliente.

## Ver também

- [[app-encaixe]] · [[open-source-self-hosted-triagem]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- [calcom/cal.diy](https://github.com/calcom/cal.diy) (README lido em 2026-11-09)
- [calcom/cal.diy](https://github.com/calcom/cal.diy): README, releases, commits e API do GitHub, lidos em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Cal.diy
